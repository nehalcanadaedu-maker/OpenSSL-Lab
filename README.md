🔐 OpenSSL Lab (Windows CMD): Private Key, Public Key & Certificate
📌 Prerequisites (Windows)
Install OpenSSL for Windows
👉 https://slproweb.com/products/Win32OpenSSL.html
During install, choose:
“Copy OpenSSL DLLs to Windows system directory”
Open CMD as Administrator
Verify:
openssl version
📁 Step 0: Create Lab Folders
mkdir openssl-lab
cd openssl-lab
mkdir keys csr certs
🔑 Step 1: Generate Private Key (Windows CMD)
openssl genrsa -out keys\private.key 2048

✔ Creates RSA private key

🔓 Step 2: Extract Public Key
openssl rsa -in keys\private.key -pubout -out keys\public.key

✔ Generates public key from private key

🧾 Step 3: Create CSR (Certificate Signing Request)
openssl req -new -key keys\private.key -out csr\request.csr

You will be prompted for:

Country Name (e.g. CA)
State (Ontario)
Organization
Common Name (localhost or your name)
🪪 Step 4: Create Self-Signed Certificate
openssl x509 -req -days 365 -in csr\request.csr -signkey keys\private.key -out certs\certificate.crt

✔ Generates certificate valid for 1 year

🔍 Step 5: View Certificate Details
openssl x509 -in certs\certificate.crt -text -noout
🔐 Step 6: Verify Key Pair Match
openssl x509 -noout -modulus -in certs\certificate.crt | openssl md5
openssl rsa -noout -modulus -in keys\private.key | openssl md5

✔ If hashes match → key pair is valid
