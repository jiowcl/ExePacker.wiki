Welcome to the ExePacker wiki!

## Usage  

```bash
ExePacker.exe target.exe
ExePacker.exe target.dll stub.bin
```

## Architecture & Workflow  

- Input Parsing: Reads the target executable, bundled assets, and packaging options.  
- Processing & Bundling: [checksum verification, custom headers, or PE section injection].  
- Output Generation: Produces the final standalone executable or package artifact.  

## FAQ & Considerations  

- Antivirus / SmartScreen False Positives: Executable packing and dynamic loading behaviors can occasionally trigger heuristic detections. Code signing and testing in target environments are recommended.  
- Working Directory & Relative Paths: Verify how relative asset paths and temporary directory cleanup behave when running the packed executable.  