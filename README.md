function askAI() {
  let question = document.getElementById("userInput").value.toLowerCase();
  let answer = "I don't understand that.";

  if (question.includes("hello")) {
    answer = "Hello! How can I help you?";
  }
  else if (question.includes("your name")) {
    answer = "I am a weak AI chatbot.";
  }
  else if (question.includes("how are you")) {
    answer = "I am fine 😊";
  }
  else if (question.includes("bye")) {
    answer = "Goodbye! Have a nice day!";
  }

  document.getElementById("reply").innerText = answer;
}
