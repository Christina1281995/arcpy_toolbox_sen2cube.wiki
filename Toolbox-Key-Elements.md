<html>
<table>
  <tr>
    <th>Component</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Login System</td>
    <td>Handles authentication using OAuth2 for the Sen2Cube.at server. Refreshes tokens automatically before they expire. Monitors inactivity and logs out users if needed.</td>
  </tr>
  <tr>
    <td>Global Session Management</td>
    <td>Uses a GLOBAL_VALS dictionary to store login state, tokens, user info, selected factbase/knowledgebase, and job status across tool interactions.</td>
  </tr>
  <tr>
    <td>Parameter Updating</td>
    <td>Dynamically enables, disables, or updates ArcGIS tool parameters based on user inputs (e.g., once logged in, show factbase list). Includes error checking/ input validation.</td>
  </tr>
  <tr>
    <td>Threading</td>
    <td>Background threads manage: <br>  - Token refresh<br>  - Inactivity monitoring<br> without freezing the ArcGIS Pro GUI.</td>
  </tr>
  <tr>
    <td>Inference Submission</td>
    <td>Packages user selections into a Sen2Cube.at Inference API request and submits it.</td>
  </tr>
  <tr>
    <td>Inference Monitoring </td>
    <td>Periodically checks the server for job completion status (Succeeded, Failed, or Aborted). Displays updates to user.</td>
  </tr>
  <tr>
    <td>Results Download and Import</td>
    <td>Once the inference is complete, results (GeoTIFFs, CSVs) are downloaded into the specified output folder and added directly into the active ArcGIS Pro map.</td>
  </tr>
  <tr>
    <td>Error Handling</td>
    <td>All inputs are validated and any error messages are shown to the user during login, AOI selection, date selection, and inference submission.</td>
  </tr>
</table>
</html>