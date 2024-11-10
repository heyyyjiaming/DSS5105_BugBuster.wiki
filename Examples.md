To demonstrate how to use our ESG data extraction tool, we provide two main methods: using our web interface or running the code locally. Here’s a step-by-step guide for each option:

## 1. Using Our Website
If you prefer a user-friendly approach, you can use our web application. Follow these simple instructions:
- **Input Your API Keys**: Navigate to the settings section of the website and enter your API keys.
- **Enter Company Name**: Input the name of the company for which you want to extract ESG data.
- **Import Your PDF File**: Upload the PDF report directly through the web interface. The system will automatically process the document and extract the relevant ESG data.

## 2. Running the Code Locally
If you want more control over the extraction process, you can run our code locally. Here’s how to do it:
- **Set up environment**: Follow the 'Get started' part to set the environment in your local machine
- **Clone the Repository**: Start by cloning our repository to your local machine
- **Prepare Your PDF Files**: Place your PDF reports in the directory `data/Reports` within the cloned repository.
- **Run the Extraction Script**: Open the file `/tests/ExtractPDF/extract.py`.
  This will initiate the extraction process for all PDF files located in the `Reports` folder.

### Output Files

Once the script runs successfully, it will generate several output files:

- **One `.txt` file** in the directory `/outputs/llama_parsed`, which contains the text extracted from your PDFs.
  - **Example Output**: 
    ```
    # Our Impact from Climate Change

    Global warming leading to national disasters impacting our business and infrastructure


    # Environment

    # Climate Change and Carbon

    As it is important to understand our initiatives in the past and how they interrelate to our current focus and strategy going forward, we have         summarised the major actions, insights and milestones in our climate strategy and journey (see Table 1).

    |YEAR|INITIATIVES/|RELEVANT INSIGHTS INTO|OUR ACTIONS|REPORT|
    |---|---|---|---|---|
    |2010|Progressive depth and breadth of carbon disclosure, reporting and external assurance|Understanding our carbon footprint and drivers.|Continuous         refinement and validation to achieve a comprehensive view of our carbon footprint.|Sustainability Reports and CDP|
    |2013|Founding member of the Australian Business Roundtable for Disaster Resilience and Safer Communities (ABR)|Research and insights into social and     economic impact of natural disasters.|Five research reports.|ABR Reports from 2013 to November 2017|
    |2015|Stakeholder and Materiality Assessment|Climate change emerged as a topic of moderate importance and moderate impact.|Mid-term energy and carbon     intensity targets set for 2020 and 2030: improvement by 30% and 50% respectively. Widen depth and scope of carbon reporting to CDP for Singapore and Australia.|SR2016|
    |2016|Life Cycle Assessment|Climate change and carbon were the most material environmental issues of concern. Almost two-thirds of our carbon footprint were in our supply chain. This was highly relevant in setting science-based Scope 3 carbon reduction targets.|Environment strategy updated to     strengthen focus on climate change and carbon. Climate risk and carbon assessment updated for our Sustainable Supply Chain Management framework.|SR2016|

    ```

- **One `.xlsx` file** in the directory `/outputs/extracted_data`, which contains the extracted ESG data organized into five key features.
  - **Example Output**: 


    | Metric                   | Value         | Unit     | Year | Comments                       |
    |--------------------------|---------------|----------|------|--------------------------------|
    | Gender Diversity          | 50           | Male Percentage (%) | 2022 | Current employees by gender     |
    | Gender Diversity          | 50           | Female Percentage (%) | 2022 | Current employees by gender     |
    | Gender Diversity          | 10           | Male Percentage (%) | 2022 | New hires and turnover by gender |

    This table can be included in the output section of your documentation to provide clear and structured information about the extracted ESG data.

- **A summary of the data** will be appended in the `Summary_table.xlsx` located in the `/outputs` directory.
  - **Example Output**: 
    | Metric       | Total Value | Year |
    |--------------|-------------|------|
    | Total Emissions | 2000 tons   | 2023 |
    | Total Water Use | 150,000 L   | 2023 |

These output files provide a comprehensive view of the ESG data extracted from the reports, making it easy to analyze and report on sustainability metrics.

#### 3. extract.py Main Functionality
The `extract.py` script is the main driver of the extraction process. It:
- Loads the PDF files from the specified directory.
- Utilizes Llama Parse to convert the PDFs to text.
- Extracts relevant ESG content using the GPT client.
- Organizes the extracted data into a structured format and saves it for further analysis.

By following these instructions, you can easily extract ESG data from PDF reports, whether through our web interface or by running the code locally on your machine.