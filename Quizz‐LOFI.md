Welcome to the QUIZZ-LOFI- wiki!
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz : Gastrulation et Reproduction</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Quiz : Gastrulation et Reproduction</h1>
        <form id="quiz-form">
            <div id="quiz"></div>
            <button type="submit">Soumettre</button>
        </form>
        <div id="result"></div>
    </div>
    <script src="script.js"></script>
</body>
</html>

body {
    font-family: Arial, sans-serif;
    text-align: center;
    background-color: #f4f4f4;
}

.container {
    width: 60%;
    margin: auto;
    background: white;
    padding: 20px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    border-radius: 10px;
}

h1 {
    color: #333;
}

.question {
    text-align: left;
    margin: 15px 0;
}

button {
    background: blue;
    color: white;
    padding: 10px;
    border: none;
    cursor: pointer;
    margin-top: 20px;
}

button:hover {
    background: darkblue;
}

#result {
    margin-top: 20px;
    font-size: 18px;
    font-weight: bold;
}
const quizData = [
    {
        question: "Qu'est-ce que la gastrulation ?",
        options: [
            "a) La formation de la coquille de l'œuf",
            "b) Le processus de formation des feuillets embryonnaires",
            "c) La fécondation de l'ovule",
            "d) La division cellulaire initiale"
        ],
        answer: "b"
    },
    {
        question: "Combien de feuillets embryonnaires sont formés lors de la gastrulation ?",
        options: ["a) Un", "b) Deux", "c) Trois", "d) Quatre"],
        answer: "c"
    },
    {
        question: "Quels sont les trois feuillets embryonnaires formés lors de la gastrulation ?",
        options: [
            "a) Chorion, amnios, allantoïde",
            "b) Blastocyste, trophoblaste, embryoblaste",
            "c) Ectoderme, mésoderme, endoderme",
            "d) Vitellus, albumen, coquille"
        ],
        answer: "c"
    },
    {
        question: "Qu'est-ce qu'un œuf alécithe ?",
        options: [
            "a) Un œuf riche en vitellus",
            "b) Un œuf pauvre en vitellus",
            "c) Un œuf sans coquille",
            "d) Un œuf de poisson"
        ],
        answer: "b"
    },
    {
        question: "Chez quels animaux trouve-t-on des œufs alécithes ?",
        options: ["a) Oiseaux", "b) Reptiles", "c) Mammifères placentaires", "d) Insectes"],
        answer: "c"
    }
];

// Affichage des questions
const quizContainer = document.getElementById("quiz");
quizData.forEach((item, index) => {
    let questionBlock = document.createElement("div");
    questionBlock.classList.add("question");

    let questionTitle = document.createElement("p");
    questionTitle.innerText = `${index + 1}. ${item.question}`;
    questionBlock.appendChild(questionTitle);

    item.options.forEach(option => {
        let label = document.createElement("label");
        let input = document.createElement("input");
        input.type = "radio";
        input.name = `q${index}`;
        input.value = option[0]; // "a", "b", "c", "d"
        label.appendChild(input);
        label.appendChild(document.createTextNode(option));
        questionBlock.appendChild(label);
        questionBlock.appendChild(document.createElement("br"));
    });

    quizContainer.appendChild(questionBlock);
});

// Validation du quiz
document.getElementById("quiz-form").addEventListener("submit", function(event) {
    event.preventDefault();
    let score = 0;
    quizData.forEach((item, index) => {
        let selected = document.querySelector(`input[name="q${index}"]:checked`);
        if (selected && selected.value === item.answer) {
            score++;
        }
    });

    let result = document.getElementById("result");
    result.innerHTML = `Tu as obtenu ${score} / ${quizData.length} !`;
});