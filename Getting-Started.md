## :computer: Installation

Installing `uniflow` takes about 5-10 minutes if you follow the 3 steps below:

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
    pip3 install uniflow
    ```
    - (Optional) If you are running one of the following `OpenAI` flows, you will have to set up your OpenAI API key. To do so, create a `.env` file in your root uniflow folder. Then add the following line to the `.env` file:
        ```
        OPENAI_API_KEY=YOUR_API_KEY
        ```

        ```

Congrats you have finished the installation!
