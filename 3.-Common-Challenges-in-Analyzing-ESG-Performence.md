Extracting ESG data from reports, particularly in formats such as PDFs, presents several challenges that can impact the quality and usability of the data. Our group aims to handle these challenges properly through a comprehensive approach to make our app more pratical and user friendly. Here are some key challenges faced during ESG data extraction:

#### 1. Data Structure
The structure of ESG data can vary significantly across different reports and formats. Common issues include:
- **Inconsistent Formatting**: ESG data may be presented in various formats (tables, bullet points, paragraphs), making it difficult to standardize extraction. We use LLM to transfer those extracted esg contents to a standard format for future analysis.
- **Nested Information**: Important data may be nested within other content, complicating extraction processes.

#### 2. Missing Values
Missing values are a frequent issue in ESG reporting. Challenges include:
- **Incomplete Data**: Reports may lack critical information, resulting in gaps in the dataset.
- **Imputation Difficulties**: Deciding how to handle missing values (e.g., imputation vs. exclusion) can affect the analysis and final outputs.

#### 3. Wrong Type Handling
Data types may not always align with expectations, leading to complications such as:
- **String vs. Numerical Data**: Numeric values may be extracted as strings, requiring conversion before analysis.
- **Categorical Data Misclassification**: ESG categories may be misclassified, impacting the integrity of the dataset.

#### 4. Unit Conversion
ESG data often uses different units of measurement, which can complicate comparisons and analyses:
- **Standardization**: Converting various units (e.g., energy consumption in kWh vs. MWh) into a consistent format is essential for meaningful analysis.
- **Precision Loss**: During unit conversion, there is a risk of losing precision or introducing errors.

#### 5. LLM Settings
Using Large Language Models (LLMs) for data extraction introduces its own set of challenges:
- **Contextual Understanding**: Ensuring that the model can accurately interpret context and nuances in ESG reporting language is crucial for effective extraction. Our group put much effort to train the model to get consistent output results.
- **Performance Evaluation**: Assessing the performance of the LLM in terms of precision and recall can be complex, particularly when dealing with diverse and unstructured data.
