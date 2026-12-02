# LSB-Image-Steganography
This is a simple command-line tool written in C to hide a secret text file inside a .bmp image without changing how the image looks. You can use -e to hide a message and -d to get it back.
# LSB Image Steganography in C

A simple command-line tool written in C that hides a secret text file inside a 24-bit `.bmp` image and extracts it back without changing how the image looks.

## How It Works
This project uses **Least Significant Bit (LSB) Steganography**. It hides your secret text inside the last bit of the image's pixel data so the human eye cannot see any difference in the picture.

## Files Included
- `main.c` – Handles command-line inputs and starts encoding or decoding.
- `encode.c` / `encode.h` – Hides the secret text inside the `.bmp` image.
- `decode.c` / `decode.h` – Extracts the hidden text back from the image.
- `common.h` – Stores the magic string signature to verify hidden data.
- `types.h` – Custom data types and status codes.
- `beautiful.bmp` – Sample cover image for testing.
- `secret.txt` – Sample secret message file for testing.

## How to Run

### 1. Compile the Code
Open your terminal and run:
```bash
gcc main.c encode.c decode.c -o stegano
2. Hide a Secret Message (Encode)
Bash
./stegano -e beautiful.bmp secret.txt stego.bmp
beautiful.bmp = Original image

secret.txt = File you want to hide

stego.bmp = Output image with the hidden message

3. Get the Secret Message Back (Decode)
Bash
./stegano -d stego.bmp decoded.txt
stego.bmp = Image containing the hidden message

decoded.txt = Output file where your secret text will be saved
