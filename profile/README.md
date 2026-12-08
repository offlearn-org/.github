# OffLearn

OffLearn is a free offline learning assistant for Windows, macOS and Linux
servers. It answers questions from a library kept on the machine itself
(English Wikipedia, a first-aid guide, and school packs for maths, English and
geography) and shows the passages each answer came from. It also works out
maths and shows the working, sets practice questions, and shows the right
emergency number and first-aid steps for 195 countries and territories.
Phones, tablets and Chromebooks use it through a web browser. Once installed, it needs no internet connection, has no accounts and sends
nothing anywhere.

```
docker run -d --name offlearn -p 127.0.0.1:8800:8800 --restart unless-stopped ghcr.io/offlearn-org/offlearn:full
```

Then open http://localhost:8800. Requirements, server use, installing without
internet and troubleshooting: **[offlearn.org/download](https://offlearn.org/download)**.

[Website](https://offlearn.org) ·
[Test results](https://offlearn.org/results) ·
[Terms and licences](https://offlearn.org/licences) ·
[Privacy](https://offlearn.org/privacy-policy) ·
[Contact](https://offlearn.org/contact)
