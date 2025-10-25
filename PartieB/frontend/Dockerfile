# Utiliser Node.js 18 Alpine pour réduire la taille et avoir des packages plus récents
FROM node:18-alpine

# Créer le dossier de travail
WORKDIR /app

# Copier package.json et package-lock.json
COPY package*.json ./

# Nettoyer le cache npm et installer avec force pour mettre à jour les dépendances
RUN npm cache clean --force && \
    npm install --force

# Copier le code source
COPY . .

# Exposer le port du frontend
EXPOSE 5173

# Lancer le frontend
CMD ["npm", "run", "dev"]