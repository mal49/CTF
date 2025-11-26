# Wiener's RSA
## Question
![DA question](./misc_crypto/image.png)

### Hint
1. Why e is so large? More secure I guess..
2. Heard of Wiener's attack?

## Exploration
so basically the first time I saw this question I genuinely have no idea what I'm looking at just a bunch of very long lists of number but looking at the hints I did my reading about [wiener's attack](https://en.wikipedia.org/wiki/Wiener%27s_attack) and I still understand nothing.

## Solution

I use tool called [RsaCtfTool](https://github.com/RsaCtfTool/RsaCtfTool)

first of all we need to install the tool and setup the vitual environment (recomended)

```
apt install python3-virtualenv\
# or for other debian based distros
apt install python3-venv
virtualenv venv
source venv/bin/activate
pip install git+https://github.com/RsaCtfTool/RsaCtfTool
```
Then run this to activate the venv

```
source venv/bin/activate
RsaCtfTool <arguments>
```
Then run this command to get the flag :)

```
RsaCtfTool -n <put n here> -e <put e here> --attack wiener --private
```
![command 1](./misc_crypto/image-3.png)

And you will get this output

![output](./misc_crypto/image-4.png)

Next make a file named **private.key** and put the private key in the file

![private key](./misc_crypto/image-5.png)

Then use this python code to get the d (the flag!)

```
from Cryptodome.PublicKey import RSA

# Load the private key
with open("private.key", "r") as f:
    key = RSA.import_key(f.read())

# Extract d (private exponent) as a decimal integer
d = key.d
print("d =", d)
```
Lastly just run the code

```
python get_the_d.py
```
Then you will get this output

![python output](./misc_crypto/image-6.png)

BAAMM YOU GOT THE FLAG!!
