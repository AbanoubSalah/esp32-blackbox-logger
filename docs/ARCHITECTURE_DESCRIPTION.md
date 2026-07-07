# Architecture Description

**Target Environment:** ESP32-S3 Target Hardware & QEMU Emulation (Xtensa-LX7 CPU core)  
**Verification Framework:** Unity Unit Testing  

---

Generally used development rules

* All tests were on QEMU emulating the Xtensa-LX7 CPU
* Modbus-CRC-16 LUT implementation were used throughout the project also there is an option to switch it's implementation to pure mathematical calculation
* Dependency injection were used to allow for mock testing and for future porting


## Blackbox Logger Module

Features

* Power-loss resilient logging
* CRC-protected entries
* Circular buffer with overwrite protection
* Replay support for deferred transmission
* Designed for high-reliability embedded systems

### Flush Function

* Flush buffered data to flash taking into account wrap-around at flash-end
* Calls notify callback if set and replay available
* Log entry format is as follows
```mermaid
packet

0-31: "Header Magic"
32-63: "Monotonic ID"
64-95: "Payload Length"
96-111: "Payload Data (Variable)"
112-127: "CRC-16-Modbus"
128-159: "Tail Magic"
160-163: "Alignment Padding (0-3 Bytes)"
```
* Writes won't extend to next sector to prevent entry fragmentation that means every sector beginning may have a start of an entry and will fail if entry is bigger than sector length
* Function does not write buffer as a whole chunk it tries to fill available sector space first if possible to save on space
* Replay/Write offsets interaction behavior is configurable in kconfig
  * Keep old entries: Returns with 'no memory' error code 
  * Replace old entries: Advance replay offset to the beginning of next write sector jumping-over any replay leftover in sector since they will get erased with the whole sector for coming fresh writes

```mermaid
graph TD
    Start([Start Flush]) --> CheckSpace{Does entry fit in<br/>current sector?}
    
    CheckSpace -- No --> FragCheck{Is entry size ><br/>Sector Length?}
    FragCheck -- Yes --> ErrOversized[Return 'Oversized Entry' Error]
    FragCheck -- No --> MoveNextSector[Advance to Next Sector Boundary]
    
    MoveNextSector --> CheckPolicy{Kconfig Policy?}
    
    CheckPolicy -- Keep Old Entries --> CheckOverlapOld{Would write overwrite<br/>unread replay data?}
    CheckOverlapOld -- Yes --> ErrNoMem[Return 'No Memory' Error]
    CheckOverlapOld -- No --> EraseSector[Erase Next Sector]
    
    CheckPolicy -- Replace Old Entries --> AdvanceReplay[Advance Replay Offset past<br/>target sector to next sector start]
    AdvanceReplay --> EraseSector
    
    CheckSpace -- Yes --> FillSector[Fill remaining space in current sector]
    EraseSector --> FillSector
    
    FillSector --> ConstructEntry[Append Header + Payload + Tail + Padding]
    ConstructEntry --> WriteFlash[Write Chunks to Flash]
    WriteFlash --> CallbackCheck{Notify Callback Set<br/>&& Replay Available?}
    

    CallbackCheck -- Yes --> TriggerCallback[Synchronously Execute Notify Callback]
    CallbackCheck -- No --> End[End Flush]
    TriggerCallback --> End
```

### Next Replay Function

On-Corrupt entry recovery strategy

* If entry validation fails, assume flash corruption or power-loss mid-write
* Synchronize replay_offset to write_offset to prevent undefined behavior
* This guarantees forward progress at the cost of losing corrupted entries

```mermaid
graph TD
    Start([Read Next Replay Entry]) --> ValidateHeader[Validate Header Magic & Length]
    ValidateHeader -- Valid --> ValidateTail[Validate CRC-16 & Tail Magic]
    
    ValidateTail -- Valid --> IsProcessedCallback[Pass Valid Entry to Callback Function]
    IsProcessedCallback --Processed--> AdvanceReplay[Advance Replay by one entry]
    AdvanceReplay --> End
    IsProcessedCallback --NotProcessed--> End
    
    ValidateHeader -- Invalid/Corrupt --> SyncOffsets[Sync replay_offset to write_offset]
    ValidateTail -- Invalid/Corrupt --> SyncOffsets
    
    SyncOffsets --> End([End Replay])
```

### Recover Function

* Recover Logger parameters first using provided parameters if not valid it binary searches for "head sector" a sector which has the highest entry ID at it's beginning then linearly search that "head sector" for the highest ID

```mermaid
graph TD
    Start([Start Recover]) --> CheckHints{Are provided<br/>parameter hints valid?}
    
    CheckHints -- Yes --> LinearSearch[Linearly search<br/>for highest overall ID]
    CheckHints -- No --> BinarySearch[Binary Search Flash Sectors]

  BinarySearch --> ReadSectorStart[Read Entry ID at Sector Start]

    ReadSectorStart --> ValidateEntry{Is Entry Valid?<br/>Not 0xFF / Torn}
    ValidateEntry -- No --> IgnoreSector[Ignore & Keep Searching]
    ValidateEntry -- Yes --> EvaluateID[Compare Monotonic IDs]

    IgnoreSector --> BinarySearch
    EvaluateID --> BinarySearch

    BinarySearch --> FindHeadSector[Identify 'Head Sector'<br/>with highest entry ID at start]
    FindHeadSector --> LinearSearch
    LinearSearch -- Yes --> RestoreState[Reconstruct Write/Replay Offsets]
    LinearSearch -- No --> SetDefault[Set Parameters to Defaults]
    SetDefault --> RestoreState

    RestoreState --> End([Recovery Complete])
```

### Testing

Implemented mocked flash for testing:

* TEST_CASE ("Write and read single entry", "[blackbox]")
* TEST_CASE ("CRC should fail with corrupt data", "[blackbox]")
* TEST_CASE ("End magic corruption should fail", "[blackbox]")
* TEST_CASE ("Multiple entries iteration", "[blackbox]")
* TEST_CASE ("Wraparound write", "[blackbox]")
* TEST_CASE ("Recovery after reboot", "[blackbox]")
* TEST_CASE ("Batch flush triggered", "[blackbox]")
* TEST_CASE ("Reject oversized entry", "[blackbox]")
* TEST_CASE ("Recovery skips torn write (power loss)", "[blackbox]")
* TEST_CASE ("Fuzz: random corruption resilience", "[blackbox]")
* TEST_CASE ("Benchmark: write throughput", "[blackbox]")
* TEST_CASE ("Long run stability (wrap + reuse)", "[blackbox]")
* TEST_CASE ("ID Wrap-around recovery", "[blackbox]")
* TEST_CASE ("Perfect sector boundary alignment", "[blackbox]")
* TEST_CASE ("Recovery from corrupted parameters hint", "[blackbox]")
* TEST_CASE ("Stale data ghosting prevention", "[blackbox]")
* TEST_CASE ("Flush resilience on hardware failure", "[blackbox]")

---

