Welcome to the ExePacker wiki!

## Usage  

```bash
ExePacker.exe target.exe
ExePacker.exe target.dll stub.bin
```

## FAQ & Considerations  

- Antivirus / SmartScreen False Positives: Executable packing and dynamic loading behaviors can occasionally trigger heuristic detections. Code signing and testing in target environments are recommended.  
- Working Directory & Relative Paths: Verify how relative asset paths and temporary directory cleanup behave when running the packed executable.  