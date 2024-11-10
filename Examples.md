### Example

To demonstrate how to use our ESG data extraction tool, we provide two main methods: using our web interface or running the code locally. Here’s a step-by-step guide for each option:

#### 1. Using Our Website
If you prefer a user-friendly approach, you can use our web application. Follow these simple instructions:
- **Input Your API Keys**: Navigate to the settings section of the website and enter your API keys.
- **Enter Company Name**: Input the name of the company for which you want to extract ESG data.
- **Import Your PDF File**: Upload the PDF report directly through the web interface. The system will automatically process the document and extract the relevant ESG data.

#### 2. Running the Code Locally
If you want more control over the extraction process, you can run our code locally. Here’s how to do it:
- **Clone the Repository**: Start by cloning our repository to your local machine
- **Prepare Your PDF Files**: Place your PDF reports in the directory `data/Reports` within the cloned repository.
- **Run the Extraction Script**: Open the file `/tests/ExtractPDF/extract.py`.
  This will initiate the extraction process for all PDF files located in the `Reports` folder.

- **Output Files**: Once the script runs successfully, it will generate several output files:
  - One `.txt` file in the directory `/outputs/llama_parsed`, which contains the text extracted from your PDFs.
  - One `.xlsx` file in the directory `/outputs/extracted_data`, which contains the extracted ESG data organized into five key features.
  - A summary of the data will be appended in the `Summary_table` located in the `/outputs` directory.

#### 3. extract.py Main Functionality
The `extract.py` script is the main driver of the extraction process. It:
- Loads the PDF files from the specified directory.
- Utilizes Llama Parse to convert the PDFs to text.
- Extracts relevant ESG content using the GPT client.
- Organizes the extracted data into a structured format and saves it for further analysis.

By following these instructions, you can easily extract ESG data from PDF reports, whether through our web interface or by running the code locally on your machine.