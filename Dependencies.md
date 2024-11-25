here is a an overview over the dependencies used in the project



![bilde](https://github.com/user-attachments/assets/0d9e7f5a-f76f-4038-846c-f59cd17ca1a2)
![bilde](https://github.com/user-attachments/assets/1c3f18e0-0fe0-4f83-ac55-9a954207ab9e)
![bilde](https://github.com/user-attachments/assets/91198a47-a65c-463b-ba2a-46571dc9ed25)
![bilde](https://github.com/user-attachments/assets/45e792a7-52df-44a8-8f95-9059da7cc3ed)
![bilde](https://github.com/user-attachments/assets/d5cebbe8-54a5-4c2d-8f00-079b397750ba)
![bilde](https://github.com/user-attachments/assets/06818c5a-26de-4bb7-b119-ce4e258e8f8b)


# Installation

## 1. Clone the project:

bash git clone https://github.com/JonAarebakk/Gruppe6_kartverket.git cd project-name

## 2. Install Dependencies:

dotnet restore

## 3. Install Entity Framework Tool

dotnet tool install --global dotnet-ef

## 4. Create Migrations:

dotnet ef migrations add InitialCreate

## 5. Update Database:

dotnet ef database update

## 6. Docker compose:

Navigate to the docker-compose.yml file, and then run     docker-compose up --build

## 7. Run the Project:

dotnet run


