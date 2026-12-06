# ASCII Art Web

## Description

ASCII Art Web is a web-based application that converts user input text into ASCII art using different banner styles. The application provides an interactive interface where users can select from multiple banner formats (standard, shadow, and thinkertoy) and generate beautifully formatted ASCII art output.

## Authors

- L2E Team

## Usage: How to Run with Docker

### Prerequisites

- Docker

### Building the Docker Image

Build the Docker image with the following command:

```bash
docker build -t ascii-art-web-docker:1.0 .
```

This command builds an image named `ascii-art-web-docker` with version tag `1.0`.

### Running the Container

Run a container from the built image:

```bash
docker run --name docker-container -p 4000:4000 ascii-art-web-docker:1.0 .
```

This command:

- Creates a container named `docker-container`
- Maps port 4000 on your machine to port 4000 in the container
- Runs the application

### Accessing the Application

Once the container is running, open your web browser and navigate to:

```
http://localhost:4000
```

Enter your text in the input field, select a banner style, and click submit to generate ASCII art.

## Implementation Details: Algorithm

### Architecture

The application follows a simple MVC-like pattern with:

- **Main Server** (`main.go`): Sets up HTTP routes and starts the server on port 3000
- **Handlers** (`handlers.go`): Manages HTTP requests and responses
- **Banner Files** (`banner/`): Contains ASCII art character definitions for different styles
- **Templates** (`templates/`): HTML templates for the user interface
- **Runner** (`runner.go`): Core logic for converting text to ASCII art

### ASCII Art Generation Algorithm

1. **Banner Selection**: The application reads the appropriate banner file based on user selection (standard.txt, shadow.txt, or thinkertoy.txt)

2. **Character Mapping**: Each printable ASCII character is represented in the banner file across 9 lines:
   - Each character occupies 9 lines in sequence
   - Characters are indexed by their ASCII value offset from space (32)
3. **Text Processing**:
   - Input text is split by newline characters
   - For each line in the input, the algorithm iterates through 8 visual lines (0-7)
   - For each character in the input line, it calculates the starting position: `pos = (ASCII_value - 32) * 9`
   - The corresponding ASCII art for that character at the current line is retrieved and concatenated

4. **Output Generation**: The generated ASCII art is formatted and returned to the user through the web interface

### Routes

- `GET /`: Displays the home page with input form
- `POST /ascii-art`: Processes form submission and returns generated ASCII art

### Banner Styles

- **standard.txt**: Classic ASCII art style
- **shadow.txt**: Shadow effect style
- **thinkertoy.txt**: Thin character style
