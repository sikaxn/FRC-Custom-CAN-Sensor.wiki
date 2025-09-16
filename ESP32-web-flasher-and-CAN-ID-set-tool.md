# Web flasher source code

https://github.com/sikaxn/sikaxn.github.io/tree/master/customcanespfw

# Step 1: Export compiled binary from Arduino IDE

## 1. Select Other board and port

<img alt="image" src="https://github.com/user-attachments/assets/655efc4e-68ea-4ee0-8774-3a69a096aa87" />
<img alt="image" src="https://github.com/user-attachments/assets/b0a06e9a-369b-4a44-88e3-4f50bfa5f4c1" />

Please select ESP32 Dev Module

## Step 2: Export compiled binary

<img src="https://github.com/user-attachments/assets/d4cf61df-42a0-48e6-8b7e-44c1422fc517" />

<img  src="https://github.com/user-attachments/assets/1e25bb1b-b8f7-4734-b126-9934664036bf" />

Go to the build folder under your sketch

<img width="615" height="197" alt="image" src="https://github.com/user-attachments/assets/9796804c-6d04-4998-87c6-cbca737c73d1" />

Copy the merged bin file to your web server.

## Step 3: prepare manifest json file

Update path and name of your .bin file.

```
{
  "name": "New firmware",
  "version": "1.0.0",
  "builds": [
    {
      "chipFamily": "ESP32",
      "improv": false,
      "parts": [
        {
          "path": "../firmware/New-firmware.bin",
          "offset": 0
        }
      ]
    }
  ]
}
```
Save this .json to manifest.

## Step 5: update firmwarelist.json

Add an entry into the json

```
    {
      "id": "new-fw",
      "label": "New firmware",
      "manifest": "manifest/new-fw.json"
    }
```


# To test locally. 

You can't click on index.html as ESP Web Tool must get firmware from HTTP server.
To test locally, run this in the terminal on your html directory
```
python -m http.server 5000
```
