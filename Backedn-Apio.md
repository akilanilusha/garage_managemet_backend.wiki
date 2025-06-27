<div>
  <h2>API Documentation – Common Format</h2>

  <h3>Endpoint</h3>
  <p><strong>[METHOD]</strong> /api/{resource}/{action}</p>
  <p><em>Description:</em> Brief explanation of what this API does.</p>

  <hr>

  <h3>Request</h3>
  <p><strong>Method:</strong> GET | POST | PUT | DELETE</p>
  <p><strong>URL:</strong> /api/example/endpoint</p>

  <h4>Headers</h4>
  <pre>
{
  "Content-Type": "application/json",
  "Authorization": "Bearer &lt;token&gt;"
}
  </pre>

  <h4>Request Body (JSON)</h4>
  <pre>
{
  "field1": "value1",
  "field2": "value2"
}
  </pre>

  <hr>

  <h3>Response</h3>

  <h4>Success Response (200 OK)</h4>
  <pre>
{
  "status": "success",
  "data": {
    "id": 1,
    "field1": "value1",
    "field2": "value2"
  },
  "message": "Action completed successfully"
}
  </pre>

  <h4>Error Response (400/401/500)</h4>
  <pre>
{
  "status": "error",
  "message": "Invalid request or internal server error"
}
  </pre>

  <hr>

  <h4>Notes</h4>
  <ul>
    <li>Include a valid token in the Authorization header if required.</li>
    <li>Use PUT for updates and POST for creation.</li>
  </ul>
</div>
