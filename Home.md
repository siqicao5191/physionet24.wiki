## PNG Data Generation
- [PTB-XL Data Explanation](https://github.com/sikicode/physionet24/wiki/PTB%E2%80%90XL-Data-Explanation)

- [Tutorial: Time Series WFDB Waveform ECG -> Png ECG Images Generation in one Batch](https://github.com/sikicode/physionet24/wiki/Generate-ECG-Png-Images-in-a-Singel-Batch-from-PTB%E2%80%90XL-WFDB-format-ECG-Time-Series-files)
## PNG Digitizer
- [Existing Tools to Convert 500Hz 10s ECG PNG to 12x5000 Vector](https://github.com/sikicode/physionet24/wiki/Existing-Tools-to-Convert-500Hz-10s-ECG-PNG-to-12x5000-Vector)
## Communication
- [Email Corpus](https://github.com/sikicode/physionet24/wiki/Email-Corpus)
## Timeline
Task1: Img -> through Denoise -> denoised img2 -> SNR evaluation-> 12x5000 signal （25-27 days）

Ground Truth generator command:

`python gen_ecg_images_from_data_batch.py -i input_file -o output_file -se 10 --store_text_bounding_box --bbox --random_grid_present 0 --random_add_header 0 `

Task2: Classification from either signal or denoised img 
   - 有模型，需要integration
