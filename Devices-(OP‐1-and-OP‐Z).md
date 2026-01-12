This project supports the Teenage Engineering OP-1 and OP-Z. It does not support the OP-1 Field or OP-XY. If you are interested in adding support, that would be great! Feel free to make pull requests. However, I do not own these devices and cannot test.

Both the OP-1 and OP-Z support the same audio file format. 16-bit 44.1khz mono `.AIFF` audio files. Depending on if the samples are drum or synth samples, they can be up to 12 or 6 seconds.

# OP-Z
The OP-Z is Teenage Engineering's budget synthesizer (though not as budget as the Pocket Operators). It contains 32mb of storage, with 24mb usable. With this little storage, you cannot fill all 80 sample slots without running out of space. Additionally, since the sample memory is only 24mb, using the entire storage of the device will "overfill" the sample storage, and some samples will be deleted by the OP-Z on next boot.

The OP-Z has an extensive folder structure for storing samples. There's 1 folder for each instrument (kick, snare, hat, perc, lead, bass, chord, arp), with 10 sub folders that can each contain 1 sample. The OP-1Z sample manager app handles the sample format and folder structure automatically.

# OP-1
The OP-1 is most famous Teenage Engineering device. With a virtual 4-track tape recorder, storage for 42 synth samples, 42 drum samples, and 100 patches, the OP-1 is the easiest to load samples on to.

However, the device still has the sample format limitations. This app will automatically convert the sample to the correct format on drop.

# Other Teenage Engineering Devices
The OP-1 Field is an upgraded version of the OP-1, with more storage, easier file formats (supports `.WAV`), more synthesizer engines, and much more. However, the OP-1 Field communicates with your computer over MTP, as opposed to appearing as a flash drive.

The OP-XY is a new device, and is a sort-of hybrid of the OP-1 format with the OP-Z synths and sequencing. This device also communicates over MTP.

While I am interested in supporting these devices, the requirement of MTP communication and my lack of hardware to test limits my ability. If you own an OP-XY or OP-1 field and would be interested in testing or contributing to this project, please contact me at [romangarms@gmail.com](mailto:romangarms@gmail.com).