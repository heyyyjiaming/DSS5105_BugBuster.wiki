The process of extracting ESG information from reports involves several key steps, each designed to ensure that the data is accurately captured, standardized, and prepared for analysis. Our approach utilizes advanced tools like Llama parse, GPT to facilitate this extraction. By following this structured approach to ESG information extraction, we ensure that our data is not only accurate but also organized in a way that supports comprehensive analysis and reporting. Below are the main components of our ESG information extraction process:

![](https://github.com/heyyyjiaming/DSS5105_BugBuster/blob/main/image/5105.jpg)

#### 1. PDF to Text Conversion
The first step in our extraction process is converting PDF documents into machine-readable text. We utilize **Llama Parse**, a powerful tool designed for efficient PDF parsing. This tool allows us to:
- **Extract Text**: Convert the various formats of ESG reports into plain text, preserving the structure and context of the content.
- **Handle Complex Layouts**: Effectively manage PDFs with complex layouts, ensuring that tables, lists, and narratives are accurately represented in the extracted text.

#### 2. Extract ESG Contents
Once the text is extracted, we develop a **GPT 4o mini client** named **identify_client** to analyze the content and identify relevant ESG information. This client performs the following functions:
- **Content Extraction**: Use the LLM capabilities to sift through the text and pinpoint sections that pertain to ESG metrics and indicators.
- **Format Conversion**: Transform the extracted content into a structured, computer-readable format, such as transfering a table to a JSON object, which facilitates further processing and integration with other systems.

#### 3. Standardizing the ESG Contents for Data Frame Creation
To ensure that the extracted ESG data is ready for future processing, we create a **GPT 4o client** named **standardize_client** that organizes the information into a structured data frame. This step includes:
- **Defining Features**: The data frame includes five key features essential for ESG analysis, such as:
  - **Label**: The specific ESG category (according to the 'Topic' in SGX Core ESG metrics).
  - **Metric**: The specific category of 'Label' (according to the 'Metrics' in SGX Core ESG metrics).
  - **Unit**: The unit of extracted quantitative value associated with the metric.
  - **Year**: The reporting year for the data.
  - **Value**: The quantitative or qualitative value associated with the metric.
- **Storing the Data Frame**: The organized data frame is then stored in a suitable format (.xlsx) for easy retrieval and processing in subsequent analysis steps.

#### 4. Converting the Data Frame to a Summary Format and Data Cleaning
The last step involves converting the data frame into a summary format that is suitable for reporting, analysis and comparing with other companies. This includes:
- **Data Cleaning**: Implementing processes to handle errors, remove duplicates where appropriate. This step is crucial for ensuring the integrity and reliability of the data.
- **Summary Generation**: Creating a summarized version of the data frame that highlights key ESG metrics. This summary aids in quick assessments and facilitates stakeholder reporting.
