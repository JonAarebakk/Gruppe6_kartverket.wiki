# Windows: 
## 1. Clone repo https://github.com/JonAarebakk/Gruppe6_kartverket.git
## 2. Open .snl file in VS 
## 3. Open docker desktop 
## 4. Choose docker-compose as project in VS 
## 5. Run in VS 
## 6. Trust certificate 
## 7. If Maridb doesn´t start then start it manually in docker
## 8. If project doenst open browser, go into the projects container in docker, press inspect scrolldown to row 281:  "HostPort": "xxxxx". In the browser enter https://localhost:xxxxx , the x's are randomly picked ports in your computer



# MacOS: 
## 1. Clone repo https://github.com/JonAarebakk/Gruppe6_kartverket.git
## 2. open with rider 
## 3. open docker desktop 
## 4. choose docker-compose as project in rider 
## 5. run 
## 6. Trust certificate(If asked) 
## 7. If container doesn't start correctly delete both and run docker-compose again 
## 8. Inspect gruppe6_kartverket-gruppe6_kartverket.mvc-1 container and find this line 281:    "HostPort": "xxxxx" 9. Copy the number and enter in the browser https://localhost:xxxxx  IMPORTANT: xxxxx is a different number each time

