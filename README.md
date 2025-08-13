<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Trắc nghiệm 10 câu</title>
<style>
  body { font-family: Arial, sans-serif; background: #f0f0f0; text-align: center; margin: 0; padding: 20px; }
  .quiz-box { background: white; max-width: 600px; margin: auto; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
  h1 { margin-top: 0; }
  .options { display: flex; flex-direction: column; gap: 10px; margin-top: 20px; }
  button { padding: 10px; font-size: 16px; border-radius: 6px; border: none; cursor: pointer; background: #3498db; color: white; transition: background 0.2s; }
  button:hover { background: #2980b9; }
  .result { font-size: 20px; font-weight: bold; margin-top: 20px; }
</style>
</head>
<body>

<div class="quiz-box">
  <h1 id="question">Câu hỏi sẽ hiện ở đây</h1>
  <div id="options" class="options"></div>
  <div class="result" id="result"></div>
</div>

<script>
  // Danh sách câu hỏi (10 câu)
  const questions = [
    { q: "Thủ đô của Việt Nam là gì?", options: ["Hà Nội", "Hồ Chí Minh", "Đà Nẵng", "Huế"], answer: 0 },
    { q: "2 + 2 = ?", options: ["3", "4", "5", "2"], answer: 1 },
    { q: "Trái Đất quay quanh gì?", options: ["Mặt Trời", "Mặt Trăng", "Sao Hỏa", "Sao Kim"], answer: 0 },
    { q: "Sông nào dài nhất Việt Nam?", options: ["Sông Hồng", "Sông Mekong", "Sông Đồng Nai", "Sông Đà"], answer: 1 },
    { q: "Ai là tác giả Truyện Kiều?", options: ["Nguyễn Du", "Nguyễn Trãi", "Hồ Xuân Hương", "Tố Hữu"], answer: 0 },
    { q: "H2O là công thức của?", options: ["Nước", "Oxi", "Hydro", "Muối"], answer: 0 },
    { q: "Động vật nào là loài có vú?", options: ["Cá mập", "Chim cánh cụt", "Cá heo", "Ếch"], answer: 2 },
    { q: "Cầu thủ nào được gọi là 'Vua bóng đá'?", options: ["Pele", "Ronaldo", "Messi", "Maradona"], answer: 0 },
    { q: "Việt Nam thuộc châu lục nào?", options: ["Châu Âu", "Châu Á", "Châu Phi", "Châu Mỹ"], answer: 1 },
    { q: "HTML viết tắt của?", options: ["HyperText Markup Language", "HighText Machine Language", "Hyper Tool Multi Language", "Home Tool Markup Language"], answer: 0 }
  ];

  let currentQuestion = 0;
  let score = 0;

  function showQuestion() {
    const q = questions[currentQuestion];
    document.getElementById("question").textContent = `Câu ${currentQuestion+1}: ${q.q}`;
    const optionsDiv = document.getElementById("options");
    optionsDiv.innerHTML = "";
    q.options.forEach((opt, i) => {
      const btn = document.createElement("button");
      btn.textContent = opt;
      btn.onclick = () => checkAnswer(i);
      optionsDiv.appendChild(btn);
    });
  }

  function checkAnswer(selected) {
    if (selected === questions[currentQuestion].answer) {
      score++;
    }
    currentQuestion++;
    if (currentQuestion < questions.length) {
      showQuestion();
    } else {
      endQuiz();
    }
  }

  function endQuiz() {
    document.getElementById("question").textContent = "Hoàn thành!";
    document.getElementById("options").innerHTML = "";
    document.getElementById("result").textContent = `Bạn trả lời đúng ${score} / ${questions.length} câu.`;
  }

  // Bắt đầu quiz
  showQuestion();
</script>

</body>
</html>
