# ⚙️ Installation

## 🛠️ Prérequis
- PHP 8.x avec Composer
- Laravel 10+
- Kotlin pour l’application mobile
- Node.js (si front en Vue.js)

## 🚀 Étapes d’installation
1. **Cloner le projet**
   ```sh
   git clone https://github.com/DevZakariaAz/TechLab-Pro.git
   cd TechLab-Pro 
   ```

2. **Installer les dépendances**

   ```sh
   composer install
   npm install
   ```

3. **Configurer l’environnement**

   ```sh
   cp .env.example .env
   php artisan key:generate
   ```

4. **Lancer le projet**

   ```sh
   php artisan serve
   ```
