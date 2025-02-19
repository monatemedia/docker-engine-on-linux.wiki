# Python Virtual Environments

It looks like you're still using the virtual environment for `python-django-achievementhq` while trying to run the `docker-django-demo` project. You need to deactivate the current environment and activate the correct one. Here’s what to do:

### Steps to Fix:
1. **Exit the current virtual environment**  
   Run:
   ```sh
   exit
   ```
   or
   ```sh
   deactivate
   ```

2. **Navigate to the `docker-django-demo` project directory**  
   If you're not already there, run:
   ```sh
   cd ~/OneDrive/Coding\ Projects/docker-django-demo
   ```

3. **Activate the correct virtual environment**  
   If you’re using `pipenv`, run:
   ```sh
   pipenv shell
   ```

4. **Install dependencies (if needed)**  
   If you get a `ModuleNotFoundError: No module named 'dotenv'`, install missing packages:
   if using `pipenv`:
   ```sh
   pipenv install
   ```

5. **Run the Django server**  
   ```sh
   python manage.py runserver
   ```

Let me know if you hit any issues! 🚀