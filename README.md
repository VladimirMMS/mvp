Backend (NestJS)

cd backend
cp .env.example .env   # edita si tu DB cambia (host/puerto/usuario/clave)
npm i
docker compose up
npm run start:dev

Frontend (Angular)
cd ../frontend
npm i
ng serve -o

(Opcional) Credenciales de prueba

admin: admin@demo.com / Admin123!
user : user@demo.com / User123!