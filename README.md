# GPU Specialization Capstone: Big Data Thrust Sort

## Project Overview
This project leverages the parallel processing power of the GPU via the CUDA Thrust library to sort massive datasets (tens of millions of floating-point numbers) in a fraction of a second. It features a Command-Line Interface (CLI) to customize the data size and output location, and it generates a detailed execution log as proof of execution.

## How to Compile
A `Makefile` is provided for easy compilation. Simply run:
\`\`\`bash
make
\`\`\`

## How to Run (CLI Arguments)
The program accepts the following CLI arguments:
* `-n [integer]` : Sets the number of elements to generate and sort.
* `-o [filename]` : Sets the name of the output log file.

**Example Command:**
\`\`\`bash
./capstone_sort -n 50000000 -o execution_log.txt
\`\`\`

Alternatively, you can run the included shell script to build and execute a 50-million element test automatically:
\`\`\`bash
./run.sh
\`\`\`

## Output
The program generates a log file containing the execution time, throughput (Millions of Elements per Second), and a sample of the sorted arrays to verify data integrity.