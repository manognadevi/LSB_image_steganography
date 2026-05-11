# Image Steganography using LSB Technique

## Overview
This project implements Image Steganography using the Least Significant Bit (LSB) technique in C programming.  
It allows users to securely hide secret text data inside BMP image files and later retrieve the hidden information through decoding.

## Features
- Encode secret text into BMP images
- Decode hidden text from stego images
- Magic string verification
- Efficient bitwise data manipulation
- File handling using C

## Technologies Used
- C Programming
- File Handling
- Bitwise Operations
- BMP Image Processing

## Project Files
```text
encode.c
decode.c
header.h
common.h
types.h
secret.txt
beautiful.bmp
stego.bmp
```

## How to Run

### Encoding
```bash
./a.out -e beautiful.bmp secret.txt
```

### Decoding
```bash
./a.out -d stego.bmp
```

## Applications
- Secure Communication
- Data Hiding
- Cybersecurity
- Digital Watermarking

## Learning Outcomes
- LSB Encoding Technique
- Bit Manipulation
- Image Processing Basics
- File Handling in C
