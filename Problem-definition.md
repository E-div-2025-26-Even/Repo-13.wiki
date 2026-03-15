<!DOCTYPE html>
<html>
<head>
    <title>Need Statement</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f6f8;
            margin: 50px;
        }
        .statement-box {
            border: 2px solid #d32f2f;
            background-color: #fff3f3;
            padding: 20px;
            border-radius: 8px;
            max-width: 600px;
            margin: auto; /* centers the box */
        }
        h2 {
            color: #d32f2f;
            text-align: center;
        }
        p {
            font-size: 18px;
            line-height: 1.6;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="statement-box">
        <h2>Need Statement</h2>
        <p>
            Create a fire fighting bot that can detect, approach, and extinguish fire 
            efficiently while ensuring safety and minimizing damage.
        </p>
    </div>
</body>
</html>
         <h3>3.1 Question and answers</h3>
  <table>
  <thead>
    <tr>
      <th>Questions</th>
      <th>Answers</th>
      <th>Objective</th>
      <th>Function</th>
      <th>Constraint</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1. In what kind of form do u need the design of bot?</td>
      <td>I would prefer the model to be more reliable and cost efficient</td>
      <td>yes</td><td></td><td></td>
    </tr>
    <tr>
      <td>2. Where will it be used?</td>
      <td>It will be used for government purposes, and easy access during crisis</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>3. Should it be portable?</td>
      <td>Yes, it should be portable and user friendly</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>4. Is this bot meant for indoor or outdoor use?</td>
      <td>It can be used in both the ways</td>
      <td>yes</td><td></td><td></td>
    </tr>
    <tr>
      <td>5. Should the bot work continuously or for short emergency durations?</td>
      <td>The bot should get alert message when there is a crisis</td>
      <td>yes</td><td></td><td></td>
    </tr>
    <tr>
      <td>6. Should the bot reduce human firefighter risk significantly?</td>
      <td>Yes, most of the risky work must be done by bot</td>
      <td>yes</td><td></td><td></td>
    </tr>
    <tr>
      <td>7. Should we combine multiple sensors for accuracy?</td>
      <td>It should contain sensors all over its body</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>8. Do you need real-time fire location mapping?</td>
      <td>The bot should navigate itself to the fire location</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>9. What is the budget for this project?</td>
      <td>This project must be done under 5000</td>
      <td></td><td></td><td>yes</td>
    </tr>
    <tr>
      <td>10. Should the robot avoid obstacle?</td>
      <td>Yes, it must detect obstacles and change direction</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>11. How should the robot respond after detecting fire?</td>
      <td>It should move towards the fire automatically</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>12. Can the robot work in heavy smoke or outdoor condition?</td>
      <td>Its performance may reduce</td>
      <td></td><td></td><td>yes</td>
    </tr>
    <tr>
      <td>13. What detection ranges it should contain?</td>
      <td>The range of the fire detection must be 1 to 3m</td>
      <td></td><td></td><td>yes</td>
    </tr>
    <tr>
      <td>14. What level of fire intensity system can handle?</td>
      <td>The system is designed for small to medium level flame</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>15. What is expected response time?</td>
      <td>The system is designed to response within 5 secs</td>
      <td></td><td></td><td>yes</td>
    </tr>
    <tr>
      <td>16. Do you expect scalability in future versions?</td>
      <td>Yes, the system is designed with modular structure logging for future integration</td>
      <td>yes</td><td></td><td></td>
    </tr>
    <tr>
      <td>17. It is wireless or wired?</td>
      <td>It is wireless, can be contented in other ways</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>18. Should there be any particular fire sensor?</td>
      <td>It should have heat and UV fire sensor</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>19. Is autonomous operation targeted?</td>
      <td>Yes, immediate detection and action are intended</td>
      <td></td><td>yes</td><td></td>
    </tr>
    <tr>
      <td>20. Is user safety prioritised?</td>
      <td>Yes, minimising human exposure to fire is core aim</td>
      <td>yes</td><td></td><td></td>
    </tr>
  </tbody>
</table>
 <h3>3.2 Identifying client's objectives</h3>
 <table border="1" cellspacing="0" cellpadding="8" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <th>Client Objectives</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Develop a compact, automatic fire-fighting robot.</td>
    </tr>
    <tr>
      <td>Ensure the robot is portable and user-friendly.</td>
    </tr>
    <tr>
      <td>Capable of operating effectively in confined indoor spaces.</td>
    </tr>
    <tr>
      <td>Prioritize user safety by minimizing human exposure to hazardous environments.</td>
    </tr>
  </tbody>
</table>
<h4>Problem definition 1.1</h4>
<table border="1" cellspacing="0" cellpadding="8" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <th>Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Design a lightweight, portable, user‑friendly fire‑fighting robot that can be easily transported, quickly deployed, and operated with minimal training, ensuring efficient performance during emergency situations.
      </td>
    </tr>
  </tbody>
</table>
<h5>3.4 Identifying Constraints</h5>
<table border="1" cellspacing="0" cellpadding="8" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <th>Constraints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Budget must not exceed 5000 rupees.</td>
    </tr>
    <tr>
      <td>Water storage capacity limited to 1–2 liters.</td>
    </tr>
    <tr>
      <td>Battery life should allow 2–3 hours of operation per charge.</td>
    </tr>
    <tr>
      <td>Must maintain a safe distance from high‑temperature zones.</td>
    </tr>
    <tr>
      <td>Must avoid collisions during navigation.</td>
    </tr>
  </tbody>
</table>
     
<table border="1" cellspacing="0" cellpadding="10" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <h7>problem Definition 1.2</h7>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Design an economical fire‑fighting robot that must be developed under a budget of Rs. 5000, 
        that should include a reservoir with a capacity of only 1–2 liters, 
        and that can operate continuously for 2–3 hours on a single charge.
      </td>
    </tr>
  </tbody>
</table>
<h8>Identifying Objectives</h8>
<table border="1" cellspacing="0" cellpadding="10" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <th>Functions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Detect fire sources using flame, temperature, and smoke sensors.</td>
    </tr>
    <tr>
      <td>Navigate obstacles autonomously while approaching fire locations.</td>
    </tr>
    <tr>
      <td>Approach the fire location with precision.</td>
    </tr>
    <tr>
      <td>Activate fire suppression system (water/CO₂/dry chemical) accurately.</td>
    </tr>
    <tr>
      <td>Provide real‑time alerts and status updates to the user during operation.</td>
    </tr>
  </tbody>
</table>
<h9>problem Definition 1.3</h9>
<table border="1" cellspacing="0" cellpadding="10" style="border-collapse: collapse; width: 100%; font-family: Arial, sans-serif;">
  <thead style="background-color: #f4f6f8;">
    <tr>
      <th>Objective Definition</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Design an automatic, compact, and efficient fire‑fighting robot capable of detecting, approaching, 
        and extinguishing indoor and outdoor fires in hazardous environments. It should be lightweight, 
        portable, and user‑friendly so that it can be easily transported, quickly deployed, and operated 
        with minimal training. It should also move effectively in restricted indoor areas, ensuring reliable 
        performance even in challenging environments.
      </td>
    </tr>
  </tbody>
</table>
