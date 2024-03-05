1. Download PTB-XL data via `wget -r -N -c -np https://physionet.org/files/ptb-xl/1.0.3/`, it takes around 3h40min. The size of the downloaded file should be around 3.0GB.
2. Git clone https://github.com/sikicode/ecg-image-kit, and make sure you are on the main branch.
3. Configure your Python version to 3.10.11, otherwise you might meet some failures during pip install.
3. Refer to [this doc](https://github.com/sikicode/ecg-image-kit/tree/main/codes/ecg-image-generator) to install python packages and run pipeline in batches.
You are all set! Now you can train and test your data over PTB-XL dataset.
Refer to https://github.com/sikicode/physionet24 to start building your ML models.
