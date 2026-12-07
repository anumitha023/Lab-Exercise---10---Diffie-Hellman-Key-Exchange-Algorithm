# Lab-Exercise---10---Diffie-Hellman-Key-Exchange-Algorithm
# Aim:
To implement Diffie Hellman Key Exchange Algorithm.

# ALGORITHM
1.Select a prime number P and a primitive root G.

2.Alice selects her private key a.

3.Bob selects his private key b.

4.Calculate Alice's public key using A = G^a mod P.

5.Calculate Bob's public key using B = G^b mod P.

6.Exchange the public keys.

7.Calculate Alice's shared secret key using B^a mod P.

8.Calculate Bob's shared secret key using A^b mod P.

9.Compare both shared keys.

10.If both keys are equal, key exchange is successful. 

# Program:
```

# Diffie-Hellman Key Exchange Algorithm

# Step 1: Publicly agreed values
P = 23
G = 5

# Step 2: Alice selects her private key
a = 6

# Step 3: Bob selects his private key
b = 15

# Step 4: Calculate public keys
A = (G ** a) % P
B = (G ** b) % P

print("Alice's Public Key:", A)
print("Bob's Public Key:", B)

# Step 5: Exchange public keys

# Step 6: Calculate shared secret key
key_Alice = (B ** a) % P
key_Bob = (A ** b) % P

print("Alice's Shared Secret Key:", key_Alice)
print("Bob's Shared Secret Key:", key_Bob)

# Step 7: Verify the keys
if key_Alice == key_Bob:
    print("Key Exchange Successful!")
else:
    print("Key Exchange Failed!")
```
# Output:
<img width="503" height="200" alt="image" src="https://github.com/user-attachments/assets/eb1c83ed-0da0-4d54-949b-6508fc4d979a" />

# Result:
Thus, the Diffie-Hellman Key Exchange Algorithm was implemented and executed successfully.
