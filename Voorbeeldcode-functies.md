# Codevoorbeelden voor functies

## Leeftijdscheck voorbeeldcode

<.!DOCTYPE html>

<.html>

<.body>

    <.h3>Vul je geboortedatum in:</h3>

    <.input type="date" id="geboortedatum">

    <.button onclick="checkLeeftijd()">Verstuur</button>

    <.p id="resultaat"></p>

    <script>
        function checkLeeftijd() {
            let dobInput = document.getElementById("geboortedatum").value;
            if (!dobInput) return alert("Vul eerst een datum in");

            let geboorteDatum = new Date(dobInput);
            let vandaag = new Date();
            
            // Bereken leeftijd in jaren
            let leeftijd = vandaag.getFullYear() - geboorteDatum.getFullYear();
            let maandVerschil = vandaag.getMonth() - geboorteDatum.getMonth();
            
            // Corrigeer als de verjaardag nog niet is geweest dit jaar
            if (maandVerschil < 0 || (maandVerschil === 0 && vandaag.getDate() < geboorteDatum.getDate())) {
                leeftijd--;
            }

            // Valideer
            if (leeftijd >= 18) {
                document.getElementById("resultaat").innerHTML = "Toegang verleend.";
            } else {
                document.getElementById("resultaat").innerHTML = "Toegang geweigerd (minimaal 18 jaar).";
            }
        }
    </script>
<./body>

<./html>
