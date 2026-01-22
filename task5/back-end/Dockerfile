# Use the latest Ubuntu image as base
FROM ubuntu:latest

# Update APT package lists
RUN apt-get update

# Upgrade all installed packages
RUN apt-get upgrade -y

# Install Python3 and pip3
RUN apt-get install -y python3 python3-pip

# Remove EXTERNALLY-MANAGED file to allow pip install
RUN rm /usr/lib/python*/EXTERNALLY-MANAGED

# Install Flask using pip3
RUN pip3 install flask

# Install Flask-CORS for cross-origin requests
RUN pip3 install flask-cors

# Set working directory
WORKDIR /app

# Copy the Python API file
COPY ./api.py /app/api.py

# Run the Flask application
CMD ["python3", "api.py"]
