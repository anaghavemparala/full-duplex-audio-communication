# full-duplex-audio-communication
A real-time full duplex audio communication system enabling simultaneous two way audio transmission between two terminals.

# Full-Duplex Audio Communication System

A C language based project focused on implementing real time, two way audio communication between two terminals using Linux.

The system aims to enable simultaneous audio transmission and reception, allowing both terminals to communicate without taking turns.

## Objectives

- Establish two-way audio communication between two terminals.
- Capture audio input through a microphone.
- Transmit audio data between the terminals.
- Receive and play audio simultaneously.
- Achieve continuous audio streaming with minimal latency.
- Explore audio processing and communication using C programming.

## Technologies and Tools


| Programming language - C 
| Compiler - GCC 
| Operating system - Linux 
| Code editor - Visual Studio Code 
| Audio recording and analysis - Audacity 
| Command-line environment - Linux Terminal 

##  System Architecture

The system consists of two communication terminals connected through a communication channel.

**Terminal A**
- Microphone captures audio input.
- C program processes audio data.
- Audio data is transmitted to Terminal B.
- Incoming audio from Terminal B is received and played.

**Terminal B**
- Microphone captures audio input.
- C program processes audio data.
- Audio data is transmitted to Terminal A.
- Incoming audio from Terminal A is received and played.

Both terminals perform transmission and reception simultaneously with minimum or no delay.

## Working Principle

1. Audio is captured through the microphone.
2. The captured audio is processed by the C program.
3. Audio data is transferred between the two terminals.
4. The receiving terminal plays the incoming audio.
5. Both terminals perform these operations concurrently to achieve full-duplex communication.

## 6. Current Status

🚧 Under Development

## 7. Learning Outcomes

- C programming and system-level programming.
- Linux terminal operations.
- Audio input/output handling.
- Real-time communication concepts.
- Concurrent transmission and reception.

## Author
Vemparala Naga Surya Anagha 
Electronics and Communication Engineering Student 
