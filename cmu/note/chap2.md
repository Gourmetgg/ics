# Representing and Manipulating Information
## information Storage
A machine level program views memory as a very large array of bytes, referred to as virtualmemory. The actual implementation uses a combination of DRAM, flash memory, disk storage, special hardware, and os to provide the program with what appears to be a monolithic byte array.
### Hexadecimal Notation
eg. 0x???(?: 0~f)
### Data Sizes
A word size indicates the nominal size of pointer data. The virtual addresses can range form 0 to $2^w -1$.
![alt text](add/ede36a5d87d45cdc9723d15d8f41e27f.jpg)

### Addressing and Byte Ordering
little endian and big endian
![alt text](add/7f802c210a04006ba89d6ca2c7a9b3c9.jpg)
Byte ordering becomes an issue. The first is binary data are communicted over a network between different machines. The second is the byte sequence representing integer data.

### Representing Strings
Each character is represented by some standard encoding, with the most commmon being the ASCII character code.

### Representing Code
use machine code

### Operation
^; &; |; ~; !; &&; ||
!, &&, || treat any nonzero argument as representing TRUE and 0 as FALSE.

### Shift
Logical and Arithmetic

## Integer Representations
![alt text](add/0256385602c19b2c3f3a936826301929.jpg)

### Unsigned Encodings
$B2U_w$ is bijection.

### Two's Complement Encodings
![alt text](add/e5f5929ee580927fb10ccbbd60c2edeb.jpg)
$B2T_w$ is bijection.

### Expanding and Truncating the Bit Representation of a Number
Expand: like left shift.
Truncating: just like a mod.

## Integer Arithmetic

### Unsigned Addition
![alt text](add/f87c7a9e572c7a0e16c0b3da2835837a.jpg)
![alt text](add/88faf478cb40763134fc6bc5a0f9eeeb.jpg)

### Two's Complement Addition
![alt text](add/ad559ca2bfb960e0a657a0b500bd5bae.jpg)
![alt text](add/afe0704da202a9e4639c3684a237111a.jpg)
![alt text](add/7bd3163a4ad8747a3fd56f743e5724d9.jpg)

### Unsigned Multiplication
just like mod

### Two's-Complement Multiplication
like mod

The shift is rouding to zero.

## Floating Point
### IEEE Floating-Point Representation
![alt text](add/6d7e3ec14f6b122a52ea7f1c2b4016bd.jpg)
### Rouding
We want a systematic method of finding the "closest" matching value that can be represented in the desired floating-point format.
We have four modes.
![alt text](add/b83e026e29b5dfb8650bbb510a081065.jpg)
We usually use round to even rounding mode.
The float-point lacks associativity.

