# Immagine Node leggera per il dev server Vite.
FROM node:22-alpine

WORKDIR /app

# Cache dei moduli: si reinstalla solo se cambiano i manifest.
COPY package.json package-lock.json ./
RUN npm ci

COPY . .

EXPOSE 5173

# Dev server in ascolto su tutte le interfacce (raggiungibile dall'host).
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
