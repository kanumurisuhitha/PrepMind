node version:v20.17.0
python version:3.10

terminal 1:

Start the backend: 

cd backend 

npm install 

npm run dev (on port 5000).

terminal 2:

Start the frontend:

npm install 

npm run dev (on port 3000).

terminal 3:

cd backend/ml

py -3.10 -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python app.py

http://localhost:8008/docs

Backend: http://localhost:5000
Frontend: http://localhost:3000