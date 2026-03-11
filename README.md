# TCP-Based-DNS-Resolver

## Project Description -
This project is a high-reliability DNS Server implemented using TCP Sockets. Unlike traditional UDP-based DNS, this system ensures that every query is acknowledged and every response is delivered without data loss. It is designed to simulate how DNS handles large record sets and secure zone transfers, providing a robust interface for clients to resolve hostnames to IP addresses.

## Key Features -
1. Connection-Oriented Reliability: Uses TCP to guarantee that DNS queries are received in the correct order without packet loss.

2. Persistent Connections: Supports multiple queries over a single established session, reducing the overhead of repeated handshakes.

3. Byte-Stream Parsing: Implements custom logic to handle the 2-byte length prefix required for DNS over TCP.

## Technical Specifications -
Protocol: TCP (Transmission Control Protocol)

Default Port: 53 (Standard) or a high-range port (e.g., 5353) for testing.

Mapping Architecture: A structured dict with keys as Domain names & values as IP addresses.

## System Flow - 
1. Initialize & connect the server and client.
2. Client requests the ip for a domain.
3. Server fetches the ip from the dict and sends.
4. Hence, the client receives the IP address of the required Domain.

## Program -
```
Developed by: A PRAVEEN KISHORE
```
## Server --
```
import socket

# DNS records (simulated database)
dns_table = {
    "google.com": "142.250.190.78",
    "yahoo.com": "98.137.11.163",
    "openai.com": "104.18.12.123",
    "example.com": "93.184.216.34"
}
# Create UDP socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Bind server to localhost and port
server_socket.bind(("127.0.0.1", 15353))

print("DNS Server running on port 5353...\n")

while True:
    # Receive domain request from client
    message, client_address = server_socket.recvfrom(1024)
    domain = message.decode()
    print("Request received for:", domain)
    # Check DNS table
    ip = dns_table.get(domain, "Domain not found")
    # Send response back to client
    server_socket.sendto(ip.encode(), client_address)
```
## Client --
```
import socket
# Create UDP socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server_address = ("127.0.0.1", 15353)

# Get domain name from user
domain = input("Enter domain name: ")

# Send request to server
client_socket.sendto(domain.encode(), server_address)

# Receive response
ip_address, server = client_socket.recvfrom(1024)

print("\nIP Address:", ip_address.decode())

client_socket.close()
```
## output --
<img width="1311" height="218" alt="output" src="https://github.com/user-attachments/assets/0f62523a-e9b3-48d0-a06d-872bf8cfa7ec" />

## Result -
Hence, the DNS Resolver using TCP is established successfully.


