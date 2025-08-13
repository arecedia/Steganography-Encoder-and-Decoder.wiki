# Home

This project implements a C++ application that utilises Least Significant Bit steganography for encoding and decoding binary data within images. The project is designed to work with Qt for the Graphical User Interface (GUI), OpenCV for image manipulation, and Google Test for unit testing.

## Table of Contents
1. [Introduction](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Introduction)
2. [Features](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Features)
3. [Getting Started](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Getting-Started)
     * [Prerequisites](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Prerequisites)
     * [Installation](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Installation)
     * [Running the Application](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Running-the-Application)
4. [Project Structure](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Project-Structure)
5. [Testing](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Testing)
     * [Test Cases](https://github.com/arecedia/Steganography-Encoder-and-Decoder/wiki#Test-Cases)

## Introduction
This project allows users to encode text which has been encrypted and then converted into binary data into images using Least Significant Bit steganography. The encoded data can later be extracted using the provided decoding mechanism.
The application is built using:
* C++ with Qt for user interface
* OpenCV for image processing
* Google Test for unit testing
The main purpose of this tool is to provide a simple and efficient way to embed hidden messages into images, as well as to hopefully get me a good mark on this coursework :).

## Features
* Graphical User Interface (GUI):
     * Encode binary data into an image.
     * Decode hidden messages from an encoded image.
* Steganography
     * Embed binary data into the blue channel of image pixels using LSB.
     * Encode the binary message with a terminator sequence to mark the end of data.
* Testing
     * Extensive unit tests are provided for encoding, decoding, and image manipulation functions using Google Test.

## Getting Started
### Prerequisites
Before getting started, there are a few things necessary for the application to run properly:
* Qt6 (for GUI development)
* OpenCV (for image manipulation)
* CMake (for build system configuration)
* Google Test (for unit testing)
A tutorial for downloading all of these dependencies is available in the module slides.

### Installation
Clone the repository
```
git clone https://github.com/arecedia/Steganography-Encoder-and-Decoder.git

cd Steganography-Encoder-and-Decoder
```

### Running the Application
**Main Window (GUI)**
Upon running the application, you will see two main buttons:
* Encode: Opens the encode dialog where you can input a message, a binary shift value, and an image to encode the message
* Decode: Opens the decode dialog where you can input the original image, the encoded image, and the binary shift value to retrieve the encoded message

**Encoding Process**
* Click Encode
* Enter the message, the binary shift value, and either utilise the "Select PNG" button to select a local PNG, or enter a URL to download a remote image.
* The image will be modified, storing the binary value of the encrypted message in the LSB of the PNGs blue pixels, with 2 images being returned to the user, the original one, and a new one called "x_encoded.png"

**Decoding Process**
* Click Decode
* Enter the paths for the original PNG and encoded PNG through utilisation of their respective buttons, and enter the binary shift value.
* Program compares the binary values, extracts the changed binary values, and then decrypts the message using the binary shift value to return it to the user

## Project Structure              
```text
├── src/
│   ├── qtDirectory/
│   │   ├── GUI.cpp
│   │   ├── GUI.h
│   │   ├── EncodeGUI.cpp
│   │   ├── EncodeGUI.h
│   │   ├── DecodeGUI.cpp
│   │   └── DecodeGUI.h
│   ├── Encryption/
│   │   ├── cipher.cpp
│   │   └── cipher.h
│   ├── ImageHandling/
│   │   ├── Decoding/
│   │   │   ├── Decoder.cpp
│   │   │   └── Decoder.h
│   │   ├── Encoding/
│   │   │   ├── Encoding.cpp
│   │   │   └── Encoding.h
│   │   ├── ImageProcessor.cpp
│   │   └── ImageProcessor.h
│   ├── OSChecker/
│   │   ├── OSChecker.cpp
│   │   └── OSChecker.h
│   ├── CMakeLists.txt
│   └── main.cpp
├── testing/
│   └── tests/
│       ├── CipherTesting.cpp
│       ├── DecoderTesting.cpp
│       ├── EncoderTesting.cpp
│       ├── ImageHandlerTesting.cpp
│       ├── MainTesting.cpp
│       └── OSCheckerTesting.cpp
│   └── CMakeLists.txt
└── README.md
```

## Testing
### Test Cases
The test suite contains the following test files:
* CipherTesting.cpp: Tests the functions responsible for converting to/from binary, as well as encrypting/decrypting, ensuring the message is properly embedded into the image as well as safe against the image being intercepted.
* DecoderTesting.cpp: Tests the decoding functionality, ensuring the hidden message can be accurately extracted from the encoded image.
* EncoderTesting.cpp: Tests the encoding functionality, ensuring the hidden message can be accurately encoded into the image.
* ImageHandlerTesting.cpp: Tests the Image Handling functionality, ensuring the image can be downloaded/processed properly.
* OSCheckerTesting.cpp: Tests the OSChecker functionality, making sure the program can properly detect the Operating System of the computer, so it can properly download a remote image