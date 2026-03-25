# repo
<!DOCTYPE html>
<head>
 <meta charset="UTF-8">
 <meta form ="Viewport" Content ="Width =direct-Width, initial Scale=1.0">
<title>Document</title>
</head>
</body>
<div>
<h2>Registration Form</h2>
<form id="Event Registration Form">
<label for ="name">Full Name</label>
<input type="text" id="name" name="name" required/>
<br/><br/>
<label for ="email">Email</label>
<input type="email" id="email" name="email" required/>
<br/> <br/>
<label for ="phone">Phone Number</label>
<input type="phone" id="phone" name="phone" required/>
<br/> <br/>
<label for ="event">Select Event</label>
<select id="event" name="event" required/>
<option value= "workshop">Workshop</option>
<option value= "seminar">Seminar</option>
<option value= "conference">Conference</option>
</select>
<br/> <br/>
<button type="submit">Register</button>
<br/> <br/>
</form>
<div class="message" name><div/>
<div>
<script>
const name= document.getElementById("Registration Form")
const mesasage= document.getElementById("Messages")
form.addEventListener(Submit, function(e) {
e.prevent Default()
const name= document.getElementById("name").value;
const name= document.getElementById("event").value;
message.textcontext="Thank You! ${name}.You are registered for ${event} event.";
});
</script>
</body>
</html>

