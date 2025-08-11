# python-developer-internship-test-4
Build a REST API with Flask Objective: Create a REST API that manages user data. Tools :Python, Flask, Postman or Curl Deliverables: Flask app with GET/POST/PUT/DELETE routes
Build a REST API with Flask
1. Setup and Initialization:
Install Flask: pip install Flask
Create a file (e.g., app.py) and initialize the Flask app.
from flask import Flask, request, jsonify
app = Flask(__name__)#
 In-memory data store for demonstration purposesusers = {}user_id_counter = 1

 API Endpoints (Routes):
GET /users: Retrieve all users.
@app.route('/users', methods=['GET'])
def get_users():
    return jsonify(list(users.values()))
   GET /users/<int:user_id>: Retrieve a specific user by ID.
   @app.route('/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    user = users.get(user_id)
    if user:
        return jsonify(user)
    return jsonify({"message": "User not found"}), 404
    POST /users: Create a new user.
    @app.route('/users', methods=['POST'])
def create_user():
    global user_id_counter
    data = request.json
    if not data or 'name' not in data:
        return jsonify({"message": "Name is required"}), 400

    new_user = {"id": user_id_counter, "name": data['name']}
    users[user_id_counter] = new_user
    user_id_counter += 1
    retPUT /users/<int:user_id>:
    Update an existing user.urn jsonify(new_user), 201
    @app.route('/users/<int:user_id>', methods=['PUT'])
def update_user(user_id):
    data = request.json
    user = users.get(user_id)
    if not user:
        return jsonify({"message": "User not found"}), 404
    
    if 'name' in data:
        user['name'] = data['name']
    return jsonify(user)
    DELETE /users/<int:user_id>: Delete a user.
    @app.route('/users/<int:user_id>', methods=['DELETE'])
def delete_user(user_id):
    if user_id in users:
        del users[user_id]
        return jsonify({"message": "User deleted"}), 200
    return jsonify({"message": "User not found"}), 404
    3. Running the Application:
Add the following to the end of app.py:
if __name__ == '__main__':
    app.run(debug=True)
    
    
    
