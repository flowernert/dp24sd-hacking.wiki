# Blackfin DSPs

It seems like Tascam have some internal expertise with [Blackfin DSP](https://en.wikipedia.org/wiki/Blackfin) 
They use them in several of their products lines ([handheld recorders](https://github.com/dr05-homebrew/dr05-homebrew), USB digital audio interface with embedded mixing/sound processing capabilities [1](https://www.scanproaudio.info/tag/tascam/) [2](https://www.tascam.eu/en/us-20x20.html)  https://www.tascam.eu/en/us-16x08.html  maybe https://www.tascam.eu/en/series_208i.html#specs https://www.tascam.eu/en/series_102i.html https://www.tascam.eu/en/mx-8a.html https://www.tascam.eu/en/dr-22wl.html https://www.tascam.eu/en/dr-70d.html DR100 DR701 DR44 DR22 DR70 https://www.tascam.eu/en/downloads/iXR SD20M

It is still to prove that this DSP is in use in the DP-24SD though

## Information on Blackfin products

Analog Devices produces the blackfin DSPs, the website is not very well structured, some interesting pages

[some DSPs product page](https://www.analog.com/en/products/landing-pages/001/adsp-sc57x-2157x-family.html)

[A²B audiobus technology, not sure if used in the product](https://www.analog.com/en/applications/technology/a2b-audio-bus.html)

## Available tools for blackfin identification and RE

[cpu_rec](https://github.com/airbus-seclab/cpu_rec) project could have the capability to recognize blackfin opcodes embedded in a binary 

Toolchain for blackfin exists according to https://github.com/dr05-homebrew/dr05-homebrew

[Analog devices SDK for audio mixer library and IDE VisualDSP++](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/bf_vocmx_00.html)

# Other tools

Firmware data visualization tools to help with sections identification 

https://sites.google.com/site/xxcantorxdustxx/home

https://github.com/dr05-homebrew/binmap