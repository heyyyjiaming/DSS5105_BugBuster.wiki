## :computer: Installation (For running code locally)

1. Create a conda environment on your terminal using:
    ```
    conda create -n uniflow python=3.10 -y
    conda activate uniflow  # some OS requires `source activate uniflow`
    ```

2. Install the compatible pytorch based on your OS.
    - If you are on a GPU, install [pytorch based on your cuda version](https://pytorch.org/get-started/locally/). You can find your CUDA version via `nvcc -V`.
        ```
        pip3 install --pre torch --index-url https://download.pytorch.org/whl/nightly/cu121  # cu121 means cuda 12.1
        ```
    - If you are on a CPU instance,
        ```
        pip3 install torch
        ```

3. Install `uniflow`:
    ```
    pip install uniflow
    ```
4. Install `llama-parse`:
    ```
    pip install llama-parse
    ```
5. Get API keys:
 - Login and get a Llama model api-key from [**https://cloud.llamaindex.ai/api-key ↗**](https://cloud.llamaindex.ai/api-key). (For converting PDF to text)
 - Login and get an Open AI api-key from [**https://platform.openai.com/settings/organization/api-keys ↗**](https://platform.openai.com/settings/organization/api-keys). (For extracting and standarding data)
 - Login and get a Serper api-key from [**https://serper.dev/login ↗**](https://serper.dev/login). (For collecting reports)
   
- (Optional) If you are running on your computer, you can set up your OpenAI API key first. To do so, create a `.env` file in `D:/apikeys/.env` Then add the following line to the `.env` file:
     ```
     OPENAI_API_KEY = sk-.....
     LLAMA_API_KEY = llx-....
     ```


Congrats you have finished the installation! Now you can Open the file `/tests/ExtractPDF/extract.py` and initiate the extraction process for all PDF files located in the `data\Reports` folder.
