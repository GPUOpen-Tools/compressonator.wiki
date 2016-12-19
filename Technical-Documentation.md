## Compressonator SDK and APP design
### Compressonator provides simplified single API interface for Application Integration

[[assets/compressonatorAPI.PNG]]
<hr>
### Inner Workings of Compressonator SDK 

[[assets/sdk_diagram.PNG]]
<hr>
### Compressonator provides performance code optimizations, uses multiple techniques to obtain trade-off between Quality and Compression speeds.

[[assets/quality_perf_sdk.PNG]]
<hr>
### Both GUI and Command Line APP share common set of management code that manages Loading, Saving, Perform Analysis, Generate MIP levels etc. 

[[assets/common_code_diagram.PNG]]
<hr>
### The Compressonator Command Line App can be used in Batch Files to process images (-fd <format> <source> <dest>) or run image analysis (-analysis <source> <dest>) while GUI app can generate a Batch File for multiple images process.

[[assets/batch_file_diagram.PNG]]
<hr>

### The Compressonator also provides analysis process. Analysis data can be used to gather statistical information for resulting images. For example, the SSIM helps determine compression artifacts such as weighting on channles, image corruption and quality.

[[assets/analysis_data.png]]
<hr>