# дз 5

отчет report.md, код starter/

запуск:
cd starter
python server.py

тесты:
cd starter
python -m unittest discover -s tests -v

docker:
cd starter
docker build -t club-rooms:hw5 .
docker run -d --name clubs -p 127.0.0.1:8000:8000 club-rooms:hw5
