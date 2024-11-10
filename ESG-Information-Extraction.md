### ESG Information Extraction

The process of extracting ESG information from reports involves several key steps, each designed to ensure that the data is accurately captured, standardized, and prepared for analysis. Our approach utilizes advanced tools and methodologies to facilitate this extraction. Below are the main components of our ESG information extraction process:

#### 1. PDF to Text Conversion Using Llama Parse
The first step in our extraction process is converting PDF documents into machine-readable text. We utilize **Llama Parse**, a powerful tool designed for efficient PDF parsing. This tool allows us to:
- **Extract Text**: Convert the various formats of ESG reports into plain text, preserving the structure and context of the content.
- **Handle Complex Layouts**: Effectively manage PDFs with complex layouts, ensuring that tables, lists, and narratives are accurately represented in the extracted text.

#### 2. Creating a GPT Client to Extract ESG Contents
Once the text is extracted, we develop a **GPT client** to analyze the content and identify relevant ESG information. This client performs the following functions:
- **Content Extraction**: Use the LLM capabilities to sift through the text and pinpoint sections that pertain to ESG metrics and indicators.
- **Format Conversion**: Transform the extracted content into a structured, computer-readable format, such as a JSON object, which facilitates further processing and integration with other systems.

#### 3. Standardizing the GPT Client for Data Frame Creation
To ensure that the extracted ESG data is ready for future processing, we create a standardized GPT client that organizes the information into a structured data frame. This step includes:
- **Defining Features**: The data frame includes five key features essential for ESG analysis, such as:
  - **Label**: The origin of the data (e.g., report title, page number).
  - **Metric**: The specific ESG category (e.g., Environmental, Social, Governance).
  - **Unit**: The unit of extracted quantitative value associated with the metric.
  - **Year**: The reporting year for the data.
  - **Value**: The quantitative or qualitative value associated with the metric.
- **Storing the Data Frame**: The organized data frame is then stored in a suitable format (.xlsx) for easy retrieval and processing in subsequent analysis steps.

#### 4. Converting the Data Frame to a Summary Format and Data Cleaning
The final step involves converting the data frame into a summary format that is suitable for reporting and analysis. This includes:
- **Data Cleaning**: Implementing processes to handle errors, remove duplicates, and fill in missing values where appropriate. This step is crucial for ensuring the integrity and reliability of the data.
- **Summary Generation**: Creating a summarized version of the data frame that highlights key ESG metrics and trends. This summary aids in quick assessments and facilitates stakeholder reporting.

By following this structured approach to ESG information extraction, we ensure that our data is not only accurate but also organized in a way that supports comprehensive analysis and reporting. This methodology positions our project to effectively contribute to informed decision-making in the realm of sustainability and corporate governance.