<!DOCTYPE html>
<html>
<body>

<h2>Hello Goodwall, my name is Imhoagene Success 👋</h2>

<input id="msg" placeholder="My message to my fellow upcoming programmers
   In programming, errors are not failures—they are lessons. Stay consistent, stay curious, and never stop coding. The future belongs to those who keep showing up 💻✨ ">
<button onclick="show()">Submit</button>

<p id="out"></p>

<script>
function show() {
  document.getElementById("out").innerHTML =
    document.getElementById("msg").value;
}
</script>

</body>
</html>
