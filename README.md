# CodeSentinel-DEMO

# Mock login function
def login(username, password):
    import sqlite3
    db = sqlite3.connect("users.db")
    cursor = db.cursor()
    
    # CRITICAL BUG: SQL Injection vulnerability (string concatenation)
    query = "SELECT * FROM users WHERE name = '" + username + "' AND pass = '" + password + "'"
    cursor.execute(query)
    
    # CRITICAL BUG: Memory leak (file/database connection is never closed!)
    return cursor.fetchone()
