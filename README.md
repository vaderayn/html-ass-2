<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Enhanced Form Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      line-height: 1.6;
    }
    table, th, td {
      border: 1px solid black;
      border-collapse: collapse;
      padding: 8px;
    }
    fieldset {
      margin-top: 20px;
      padding: 10px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Welcome to My Web Page</h1>
    <p>This page demonstrates lists, tables, media, and a complete HTML5 form.</p>
  </header>

  <section>
    <h2>📋 My Favorite Hobbies</h2>
    <ul>
      <li>Reading</li>
      <li>Coding</li>
      <li>Listening to music</li>
      <li>Traveling</li>
    </ul>
  </section>

  <section>
    <h2>📊 Weekly Schedule</h2>
    <table>
      <thead>
        <tr>
          <th>Day</th>
          <th>Activity</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Monday</td>
          <td>Study</td>
        </tr>
        <tr>
          <td>Tuesday</td>
          <td>Workout</td>
        </tr>
        <tr>
          <td>Wednesday</td>
          <td>Online Class</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section>
    <h2>🎵 Media Samples</h2>
    <h3>Image</h3>
    <img src="https://via.placeholder.com/200" alt="Placeholder Image">

    <h3>Audio</h3>
    <audio controls>
      <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
      Your browser does not support the audio element.
    </audio>
  </section>

  <section>
    <h2>📝 Registration Form</h2>
    <form action="#" method="post">
      <fieldset>
        <legend>Personal Information</legend>
        
        <label for="name">Full Name:</label><br>
        <input type="text" id="name" name="name" required minlength="3" placeholder="Enter your name"><br><br>
        
        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email" required placeholder="example@mail.com"><br><br>
        
        <label for="age">Age:</label><br>
        <input type="number" id="age" name="age" min="10" max="100" required><br><br>
        
        <label for="dob">Date of Birth:</label><br>
        <input type="date" id="dob" name="dob" required><br><br>
      </fieldset>

      <fieldset>
        <legend>Account Details</legend>
        
        <label for="username">Username:</label><br>
        <input type="text" id="username" name="username" required pattern="^[a-zA-Z0-9_]{5,}$" 
               title="At least 5 characters. Letters, numbers, and underscores only."><br><br>
        
        <label for="password">Password:</label><br>
        <input type="password" id="password" name="password" required minlength="6" placeholder="Enter password"><br><br>
        
        <label for="confirm-password">Confirm Password:</label><br>
        <input type="password" id="confirm-password" name="confirm-password" required minlength="6"><br><br>
        
        <label for="country">Country:</label><br>
        <select id="country" name="country" required>
          <option value="">--Select Country--</option>
          <option value="usa">United States</option>
          <option value="uk">United Kingdom</option>
          <option value="canada">Canada</option>
        </select><br><br>
        
        <input type="checkbox" id="agree" name="agree" required>
        <label for="agree">I agree to the terms and conditions</label><br><br>
      </fieldset>

      <input type="submit" value="Submit">
    </form>
  </section>

  <footer>
    <p>&copy; 2025 Beginner Web Dev. All rights reserved.</p>
  </footer>

</body>
</html>
