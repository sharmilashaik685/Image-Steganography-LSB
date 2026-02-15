# 🔐 Image Steganography using LSB Technique in C

## 📌 Project Overview

This project implements Image Steganography using the Least Significant Bit (LSB) technique in C programming. The system allows secure embedding and extraction of secret text data inside a BMP image without causing visible distortion to the original image.

Steganography is a technique used to hide confidential information inside another medium such as an image, audio file, or video. In this project, secret text is hidden inside a BMP image by modifying the least significant bits of pixel values. Since only the LSB is modified, the change is not visually noticeable.

This project demonstrates practical implementation of:
- File handling in C
- Bitwise operations
- BMP image format processing
- Command-line argument parsing
- Modular programming using header files

---

## 🎯 Objectives

The main objectives of this project are:

- To understand the concept of digital steganography.
- To implement LSB-based data hiding technique.
- To perform bit-level manipulation on image pixel data.
- To develop modular C code for encoding and decoding.
- To maintain image quality after embedding secret data.

---

## 🧠 Working Principle

### 🔹 What is LSB Technique?

In digital images, each pixel is represented using bits. In a 24-bit BMP image, each color channel (Red, Green, Blue) uses 8 bits.

Example:
If a pixel value is:

10110110

The least significant bit (LSB) is the rightmost bit.

By modifying only the LSB, we can embed secret data without visibly affecting the image.

---

## 🔄 Encoding Process (Hiding Data)

The encoding process works as follows:

1. The program reads the original BMP image.
2. It verifies the BMP header.
3. It reads the secret text file.
4. The following information is embedded into the image using LSB:
   - Magic string (for validation during decoding)
   - File extension of secret file
   - Size of secret file
   - Actual secret data
5. The modified image is saved as a new stego image (output.bmp).

Since only LSB bits are modified, the image appears visually unchanged.

---

## 🔍 Decoding Process (Extracting Data)

The decoding process performs the reverse operation:

1. The stego image is opened.
2. The magic string is verified.
3. The file extension is extracted.
4. The file size is extracted.
5. The hidden secret data is reconstructed.
6. The recovered data is saved into a new output file.

---

## 📂 Project File Description

### 🔹 Source Code Files

1. main.c  
   This is the entry point of the program.  
   It:
   - Parses command-line arguments
   - Identifies whether user wants encoding (-e) or decoding (-d)
   - Calls respective functions from encode.c or decode.c

2. encode.c  
   Contains all functions related to embedding secret data into the BMP image.  
   It handles:
   - Reading image data
   - LSB modification
   - Writing encoded output image

3. encode.h  
   Header file for encoding module.  
   It includes:
   - Structure definitions
   - Function declarations
   - Macros related to encoding

4. decode.c  
   Contains functions responsible for extracting hidden data from the stego image.  
   It performs:
   - Reading encoded bits
   - Reconstructing original secret data
   - Writing output file

5. decode.h  
   Header file for decoding module.  
   It contains:
   - Function prototypes
   - Required structure declarations

6. common.h  
   Contains common definitions, macros, and structures used by both encoding and decoding modules.

---

### 🔹 Sample Input Files

beautiful.bmp  
This is the original cover image used to hide secret data.

secret.txt  
This file contains the secret message to be embedded inside the image.

---

## 🛠 Technologies Used

- C Programming Language
- GCC Compiler
- File Handling (fopen, fread, fwrite, etc.)
- Bitwise Operators
- BMP Image Format Processing
- Modular Programming

---

## 💻 Compilation

Use GCC compiler to compile the program:

gcc main.c encode.c decode.c -o stego

---

## ▶️ Execution

### 🔹 Encoding

To hide secret text inside image:

./stego -e beautiful.bmp secret.txt output.bmp

This creates a new image file (output.bmp) containing the hidden data.

---

### 🔹 Decoding

To extract hidden text from stego image:

./stego -d output.bmp decoded.txt

This retrieves the hidden message and stores it in decoded.txt.

---

## 🔍 Key Concepts Implemented

- Least Significant Bit (LSB) embedding
- Binary data manipulation
- Bit masking
- Image header preservation
- Command-line interface handling
- Modular program design

---

## 🔐 Applications of Steganography

- Secure communication
- Confidential data transfer
- Digital watermarking
- Cybersecurity applications
- Data hiding in military systems

---

## 📈 Future Enhancements

- Add password-based authentication
- Encrypt secret data before embedding
- Support for PNG/JPEG formats
- GUI-based interface
- Increase embedding efficiency
- Add error detection mechanisms

---

## 👩‍💻 Author

shaik sharmila
Electronics & Communication Engineering  
C Programming | Embedded Systems 

---

## 📜 License

This project is developed for educational purposes and academic demonstration.
