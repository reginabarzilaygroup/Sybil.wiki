---
geometry: "top=2cm, bottom=2cm, left=1.5cm, right=1.5cm"
header-includes:
  - \usepackage{fancyhdr}
  - \pagestyle{fancy}
  - \fancyhead{}
  - \fancyfoot{}
  - \fancyheadoffset{0cm}
  - \fancyfootoffset{0cm}
  - \renewcommand{\headrulewidth}{0pt}
  - \renewcommand{\footrulewidth}{0pt}
linestretch: 1.1
linkcolor: blue
urlcolor: blue
---
# Guide to Sybil Docker Container

## System Requirements

### Hardware
- 15GB available storage space
- 8GB RAM
- Modern CPU
- GPU (optional but recommended for faster inference speed)

### Software
- [Docker](https://docs.docker.com/get-docker/)
- Linux (recommended)
- Basic command line knowledge

## Installation Instructions


1. Verify Docker installation. Open a terminal and run the following commands:
```bash
docker --version
docker run hello-world
```


2. Download the Sybil container:
```bash
docker pull mitjclinic/sybil
```

For a specific tag or version, at the tag name to the end. The above command is equivalent to: `docker pull mitjclinic/sybil:latest`  


4. Verify image: 
```bash
docker images
```

The list of containers should contain `mitjclinic/sybil`. eg:
```bash
REPOSITORY           TAG       IMAGE ID       CREATED         SIZE
mitjclinic/sybil   latest    ca9af764ebd9   8 weeks ago    5.41GB
```

## Local Command Line Demo

The Sybil container creates a server for an API. The API implements the endpoint
“dicom/files” to receive DICOM files through a HTTP POST request. The API will then
return predictions with the server’s response

### Running Server/Model Instructions

1. Download and extract example data
```bash
curl -o sybil_example.zip -L \
"https://www.dropbox.com/scl/fi/covbvo6f547kak4em3cjd/sybil_example.zip?rlkey=7a13nhlc9uwga9x7pmtk1cf1c&dl=0"
unzip -q sybil_example.zip
```

2. Start the container.
```bash
docker run -p 5000:5000 -d --name sybil mitjclinic/sybil
```
This will start the container in a background process.
You can verify the container is running with `docker ps`.
To see the console for the container, use `docker logs sybil`.

3. The container operates a web server. We can test the server with a simple curl command.
```bash
curl http://localhost:5000/info
```

On older versions of Sybil this may return an error. If successful, the response will be a JSON object with the server and model version information. For example:
```json
{
  "data": {
    "apiVersion": "0.2.0", 
    "modelName": "sybil", 
    "modelVersion": "1.0.3"
  }, 
  "message": null, 
  "statusCode": 200
}
```

When the container first starts, it downloads the model weights. This may take a few minutes. If you receive a message like `Recv failure: Connection reset by peer`, wait a few minutes and try again. 

4. Send a POST request to the server with the example data.
The zip file from above contains a simple shell script as well as example data. The shell script will send a POST request to the server with the example data. 
```bash
./sybil_predict.sh sybil_demo_data localhost 5000
```

The script will send a POST request to the server with the example data. The server will return a JSON object with the predictions. For example:
```
{
  "data": {
    "predictions": [
      [
        [
          0.02162881956361937, 
          0.03857256315036462, 
          0.07191945816622261, 
          0.07926975188037134, 
          0.09584583525781108, 
          0.13568094038444453
        ]
      ]
    ]
  }, 
  "message": null, 
  "metadata": null, 
  "runtime": "832.51s", 
  "statusCode": 200
}
```

The runtime will vary depending on the hardware. The above example was a laptop without a GPU. The runtime will be much faster with a GPU.

## API Documentation

### Prediction
**POST** `/dicom/files` - Takes .dcm files belonging to a single LDCT exam and returns diagnosis scores across six years.

| Field Name    | Type   | Description                                                                                                               |
|---------------|--------|---------------------------------------------------------------------------------------------------------------------------|
| `dicom`       | `File` | Dicom data file. Should be submitted multiple times, one for each DICOM file.                                             |
| ------------  |--------|---------------------------------------------------------------------------------------------------------------------------|
| `data`        | `JSON` | Required freeform JSON object. Any data contained in the object will be returned in the HTTP response JSON. Can be empty. |
|--------------|-----------|-----------------------------------------------------------------------------------------|

Response Structure:

| Field Name   | Type      | Description                                                                             |
|--------------|-----------|-----------------------------------------------------------------------------------------|
| `data`       | `JSON`    | Object containing the `predictions` object, which contains a list of prediction scores. |
|--------------|-----------|-----------------------------------------------------------------------------------------|
| `metadata`   | `JSON`    | Freeform JSON object taken from the `data` field in the request JSON                    |
|--------------|-----------|-----------------------------------------------------------------------------------------|
| `message`    | `String`  | Any relevant informational or error messages from the server. Usually `null`            |
|--------------|-----------|-----------------------------------------------------------------------------------------|
| `statusCode` | `Integer` | HTTP status code. 200 for success, 400 for client error, 500 for server error.          |
|--------------|-----------|-----------------------------------------------------------------------------------------|
| `runtime`    | `String`  | Runtime of the prediction in seconds, formatted as "123.45s".                           |
|--------------|-----------|-----------------------------------------------------------------------------------------|

### Get Information

**GET** `/info` - Returns server and model version information.

Response Structure:

| Field Name   | Subfield       | Type      | Description                                                                      |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|
| `data`       | `apiVersion`   | `String`  | Version of the API.                                                              |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|
|              | `modelName`    | `String`  | Name of the model, eg "Mirai" or "Sybil"                                         |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|
|              | `modelVersion` | `String`  | Version of the model. Models with different versions may have different weights. |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|
| `message`    |                | `String`  | Any relevant informational or error messages from the server. Usually `null`     |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|
| `statusCode` |                | `Integer` | HTTP status code. 200 for success, 400 for client error, 500 for server error.   |
|--------------|----------------|-----------|----------------------------------------------------------------------------------|

## Links
- [Sybil source code](https://github.com/reginabarzilaygroup/Sybil)
- [Ark source code](https://github.com/reginabarzilaygroup/ark) (used to package Sybil as web service)
- [Example data](https://www.dropbox.com/sh/addq480zyguxbbg/AACJRVsKDL0gpq-G9o3rfCBQa?dl=0)
- [Docker](https://www.docker.com/)
