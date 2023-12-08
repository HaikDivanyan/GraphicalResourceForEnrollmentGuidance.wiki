Welcome to the GraphicalResourceForEnrollmentGuidance wiki!

## Install

    git clone https://github.com/HaikDivanyan/GraphicalResourceForEnrollmentGuidance.git
### Set up Server
Refer to our README for more


    pip3 install virtualenv
    cd client
    python3 -m venv env 
    cd env
    source bin/activate
    ./setup.sh (run the shell script in python virtual environment)

    cd .. (client folder)
    cd .. (GraphicalResourceForEnrollmentGuidance folder)
    python manage.py makemigrations
    python manage.py migrate
    python manage.py runserver (to start development server)

## Set up Client


    cd client
    npm install
    # install packages
    npm install react-select chart.js html2canvas html2pdf canvas-to-svg react-dropzone
    npm install @mui/material @mui/icons-material @mui/x-date-pickers
    npm install @emotion/styled 
    npm install @devexpress/dx-react-scheduler @devexpress/dx-core @devexpress/dx-react-core @devexpress/dx-scheduler-core @devexpress/dx-react-scheduler-material-ui 
    npm start
