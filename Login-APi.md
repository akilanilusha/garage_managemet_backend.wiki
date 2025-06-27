<div>
  <h2>API Documentation – Login</h2>

  <h3>Endpoint</h3>
  <p><strong>POST</strong> http://localhost:5141/auth/login</p>
  <p><em>Description:</em> Authenticates a user and returns a JWT token.</p>

  <hr>

  <h3>Request</h3>
  <p><strong>Method:</strong> POST</p>
  <p><strong>URL:</strong> http://localhost:5141/auth/login</p>

  <h4>Request Body (JSON)</h4>
  <pre>
{
  "username": "admin",
  "password": "admin",
  "userRole": "admin"
}
  </pre>

  <hr>

  <h3>Response</h3>

  <h4>Success Response (200 OK)</h4>
  <pre>
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJodHRwOi8vc2NoZ...",
  "expiresIn": 43200,
  "role": "admin",
  "username": "admin"
}
  </pre>

  <hr>

  <h4>Notes</h4>
  <ul>
    <li>The token is a JWT used for authenticating future requests.</li>
    <li><code>expiresIn</code> is in seconds (12 hours = 43200).</li>
    <li><code>userRole</code> must match the expected value (e.g., "admin", "user").</li>
  </ul>
</div>
