# Utiliser Alpine pour réduire la taille
FROM node:18-alpine

# Créer le dossier de travail
WORKDIR /app

# Copier package.json et installer les dépendances
COPY package*.json ./
RUN npm install

# Copier le code source
COPY . .

# Exposer le port de l'API
EXPOSE 5000

# Utiliser npm start au lieu de dev pour la production
CMD ["npm", "start"]