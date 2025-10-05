# caileylanciloti.github.io
Dalton &amp; Cailey's Wedding RSVP
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>RSVP | Cailey & Dalton</title>

<style>
  /* 🌿 Overall theme colors */
  :root {
    --main-bg: #fff9f4;
    --card-bg: #ffffff;
    --accent: #b85c38;
    --accent-hover: #9a4829;
    --text: #2c2c2c;
    --muted: #c9a890;
    --font-heading: 'Playfair Display', serif;
    --font-body: 'Poppins', sans-serif;
  }

  body {
    background: var(--main-bg);
    font-family: var(--font-body);
    margin: 0;
    color: var(--text);
    display: flex;
    flex-direction: column;
    min-height: 100vh;
  }

  header {
    text-align: center;
    padding: 40px 20px 10px;
  }

  h1 {
    font-family: var(--font-heading);
    color: var(--accent);
    font-size: 2.4rem;
    margin-bottom: 0.4rem;
  }

  p.subtitle {
    font-size: 1rem;
    color: var(--muted);
    letter-spacing: 1px;
  }

  form {
    background: var(--card-bg);
    max-width: 480px;
    margin: 40px auto;
    padding: 30px 25px;
    border-radius: 14px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    text-align: left;
  }

  label {
    font-weight: 500;
    display: block;
    margin-top: 12px;
    color: var(--accent);
  }

  input, select {
    width: 100%;
    padding: 12px;
    margin-top: 6px;
    border-radius: 8px;
    border: 1px solid #ddd;
    font-size: 1rem;
    box-sizing: border-box;
    transition: border-color 0.2s ease;
  }

  input:focus, select:focus {
    outline: none;
    border-color: var(--accent);
  }

  button {
    width: 100%;
    padding: 14px;
    margin-top: 20px;
    background-color: var(--accent);
    color: white;
    font-size: 1.05rem;
    font-weight: bold;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.2s ease;
  }

  button:hover {
    background-color: var(--accent-hover);
  }

  .hidden {
    display: none;
  }

  .message {
    text-align: center;
    margin-top: 16px;
    font-weight: 500;
    color: var(--accent);
  }

  footer {
    text-align: center;
    font-size: 0.85rem;
    color: var(--muted);
    margin-bottom: 30px;
  }

  /* 📱 Responsive design */
  @media (max-width: 600px) {
    h1 {
      font-size: 1.8rem;
    }
    form {
      margin: 20px;
      padding: 25px 18px;
    }
  }
</style>
</head>

<body>
  <header>
    <h1>Cailey & Dalton</h1>
    <p class="subtitle">Wedding RSVP</p>
  </header>

  <form id="rsvpForm">
    <label for="guestName">Enter name as listed on invitation</label>
    <input type="text" id="guestName" placeholder="Enter Name" required />

    <div id="seatSection" class="hidden">
      <label for="attendance">Will you be attending?</label>
      <select id="attendance" required></select>
    </div>

    <button type="submit">Submit RSVP</button>
    <div class="message" id="message"></div>
  </form>

  <footer>With love, Cailey & Dalton</footer>

<script>
  // 🔗 Replace with your Google Apps Script Web App URL
  const scriptURL = "https://script.google.com/macros/s/AKfycbxfuNDAKSpcr4TTz-OnKaPSGJRoFW0UhGGL3hsNxnaVgkfilWDod_oZ76hHS88BgLJo_g/exec";

  // 🧾 Your guest list and seat counts
  const guestList = {
    "Cailey Lanciloti": 1,
    "Dalton Raley": 1,
    "April Williams": 2,
    "Brooklyn Thomas": 2,
    "Mike and Stella Crocker": 2,
    "Dylan Schaefer": 1,
    "Shannon and Jason Makowski": 2,
    "Arianna Thornton": 1,
    "Tony and Kristine Lanciloti": 3,
    "John and Donna Lanciloti": 2,
    "Will Lanciloti": 1,
    "Seth Lanciloti": 1,
    "Shelbie Ray": 1,
    "Janice Knox": 1,
    "Addison Gaitan": 1,
    "Monica Cope": 1,
    "Gage Hornsby": 1,
    "Isaiah Myatt": 1,
    
  };

  const form = document.getElementById('rsvpForm');
  const nameField = document.getElementById('guestName');
  const seatSection = document.getElementById('seatSection');
  const attendance = document.getElementById('attendance');
  const message = document.getElementById('message');

  // 🎯 When the user types their name
  nameField.addEventListener('blur', () => {
    const name = nameField.value.trim();
    message.textContent = '';
    if (guestList[name]) {
      const seats = guestList[name];
      attendance.innerHTML = `<option value="">Select an option</option>`;
      for (let i = 1; i <= seats; i++) {
        attendance.innerHTML += `<option value="${i}">${i} of ${seats} attending</option>`;
      }
      attendance.innerHTML += `<option value="0">Will not be attending</option>`;
      seatSection.classList.remove('hidden');
    } else {
      seatSection.classList.add('hidden');
      message.textContent = "Name not found on the guest list. Please check that you entered your name as it is written on your invitation/envelope or contact Cailey.";
    }
  });

  // 📨 Handle submission
  form.addEventListener('submit', e => {
    e.preventDefault();
    message.textContent = "Submitting...";
    const name = nameField.value.trim();
    const seats = guestList[name];
    const attending = attendance.value;

    if (!guestList[name]) {
      message.textContent = "Name not found on the guest list.";
      return;
    }

    fetch(scriptURL, {
      method: 'POST',
      body: JSON.stringify({ name, attending, seats }),
      headers: { 'Content-Type': 'application/json' },
    })
    .then(res => res.json())
    .then(res => {
      if (res.status === 'duplicate') {
        message.textContent = "You’ve already submitted your RSVP 💌";
      } else if (res.status === 'success') {
        message.textContent = "Thank you! Your RSVP has been recorded 🎉";
        form.reset();
        seatSection.classList.add('hidden');
      } else {
        message.textContent = "Unexpected error — please try again.";
      }
    })
    .catch(() => {
      message.textContent = "There was a network error. Please try again later.";
    });
  });
</script>
</body>
</html>

