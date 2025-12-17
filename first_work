# Import required modules from Flask
from flask import Flask, jsonify, request, abort

# Initialize the Flask application
app = Flask(__name__)

# In-memory storage for todos (simple list)
# Each todo is a dictionary with id, title, description, and completed status
todos = [
    {
        'id': 1,
        'title': 'Learn Flask',
        'description': 'Study Flask framework basics',
        'completed': False
    },
    {
        'id': 2,
        'title': 'Build API',
        'description': 'Create a REST API with Flask',
        'completed': False
    }
]

# Counter to generate unique IDs for new todos
next_id = 3

# Endpoint: GET /todos
# Returns all todos in the list
@app.route('/todos', methods=['GET'])
def get_todos():
    """Get all todos"""
    return jsonify({'todos': todos}), 200

# Endpoint: GET /todos/<id>
# Returns a single todo by its ID
@app.route('/todos/<int:todo_id>', methods=['GET'])
def get_todo(todo_id):
    """Get a specific todo by ID"""
    # Search for the todo with the matching ID
    todo = next((t for t in todos if t['id'] == todo_id), None)
    
    # If todo not found, return 404 error
    if todo is None:
        abort(404, description="Todo not found")
    
    return jsonify({'todo': todo}), 200

# Endpoint: POST /todos
# Creates a new todo item
@app.route('/todos', methods=['POST'])
def create_todo():
    """Create a new todo"""
    global next_id
    
    # Validate that request contains JSON data
    if not request.json:
        abort(400, description="Request must be JSON")
    
    # Validate that 'title' field is present
    if 'title' not in request.json:
        abort(400, description="Title is required")
    
    # Create new todo object
    new_todo = {
        'id': next_id,
        'title': request.json['title'],
        'description': request.json.get('description', ''),  # Optional field
        'completed': request.json.get('completed', False)     # Default to False
    }
    
    # Add new todo to the list
    todos.append(new_todo)
    
    # Increment the ID counter for next todo
    next_id += 1
    
    # Return the created todo with 201 status code
    return jsonify({'todo': new_todo}), 201

# Endpoint: PUT /todos/<id>
# Updates an existing todo item
@app.route('/todos/<int:todo_id>', methods=['PUT'])
def update_todo(todo_id):
    """Update an existing todo"""
    # Find the todo to update
    todo = next((t for t in todos if t['id'] == todo_id), None)
    
    # If todo not found, return 404 error
    if todo is None:
        abort(404, description="Todo not found")
    
    # Validate that request contains JSON data
    if not request.json:
        abort(400, description="Request must be JSON")
    
    # Update fields if provided in the request
    # If not provided, keep the existing values
    todo['title'] = request.json.get('title', todo['title'])
    todo['description'] = request.json.get('description', todo['description'])
    todo['completed'] = request.json.get('completed', todo['completed'])
    
    # Return the updated todo
    return jsonify({'todo': todo}), 200

# Endpoint: DELETE /todos/<id>
# Deletes a todo item
@app.route('/todos/<int:todo_id>', methods=['DELETE'])
def delete_todo(todo_id):
    """Delete a todo"""
    global todos
    
    # Find the todo to delete
    todo = next((t for t in todos if t['id'] == todo_id), None)
    
    # If todo not found, return 404 error
    if todo is None:
        abort(404, description="Todo not found")
    
    # Remove the todo from the list
    todos = [t for t in todos if t['id'] != todo_id]
    
    # Return success message
    return jsonify({'message': 'Todo deleted successfully'}), 200

# Error handler for 404 errors
@app.errorhandler(404)
def not_found(error):
    """Handle 404 errors"""
    return jsonify({'error': str(error)}), 404

# Error handler for 400 errors
@app.errorhandler(400)
def bad_request(error):
    """Handle 400 errors"""
    return jsonify({'error': str(error)}), 400

# Run the Flask application
# Debug mode enabled for development (shows detailed errors)
if __name__ == '__main__':
    app.run(debug=True, port=5000)