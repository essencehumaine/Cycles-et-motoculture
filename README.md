<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Essence Humaine – Réparation de vélos et motoculture</title>
    <style>
        /* Style moderne et responsive */
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #2c3e50, #3498db);
            color: white;
            padding: 2rem 0;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            background: #2c3e50;
            padding: 1rem;
        }
        nav a {
            color: white;
            margin: 0 1rem;
            text-decoration: none;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }
        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin: 2rem 0;
        }
        .service-card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            padding: 1.5rem;
            text-align: center;
        }
        .partenaire {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            border-radius: 8px;
            padding: 1rem;
            margin: 1rem 0;
            display: inline-block;
        }
        .partenaire img {
            max-width: 100px;
            height: auto;
        }
        footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 1rem 0;
            margin-top: 2rem;
        }
    </style>
</head>
<body>
    <header>
        <h1>Essence Humaine</h1>
        <p>Réparation de vélos électriques, vélos classiques, motoculture et petits moteurs</p>
    </header>
    <nav>
        <a href="#accueil">Accueil</a>
        <a href="#services">Nos Services</a>
        <a href="#partenaires">Nos Partenaires</a>
        <a href="#contact">Contact</a>
    </nav>
    <div class="container">
        <section id="accueil">
            <h2>Bienvenue chez Essence Humaine</h2>
            <p>je répare tout ce qui roule ou tourne et qui n'est pas autoportée : vélos, motoculture, groupes électrogènes, bétonnières, etc, je vousn propose aussi un service de magasins avec la vente de piéces d'usure mais aussi des accessoires style casque, gant ....</p>
        </section>
        <section id="services" class="services">
            <div class="service-card">
                <h3>Vélos Électriques</h3>
                <div class="partenaire">
                    <p>Diagnostic officiel <strong>Bosch</strong></p>
                    <!-- Remplace le lien ci-dessous par le logo Bosch si tu l'as -->
                     </div>
                <p>Diagnostic, réparation et entretien de vélos électriques (moteurs Bosch et autres marques).</p>
            </div>
            <div class="service-card">
                <h3>Vélos Classiques</h3>
                <p>Réparation et révision de tous types de vélos.</p>
            </div>
            <div class="service-card">
                <h3>Motoculture</h3>
                <p>Entretien et réparation de tondeuses, débroussailleuses, etc.</p>
            </div>
            <div class="service-card">
                <h3>Petits Moteurs</h3>
                <p>Réparation de groupes électrogènes, bétonnières, etc.</p>
            </div>
        </section>
        <section id="partenaires">
            <h2>Nos Partenaires</h2>
            <div class="partenaire">
                <p>Nous sommes <strong>partenaire officiel Bosch</strong> pour le diagnostic des vélos à assistance électrique équipés de moteurs Bosch.</p>
                <!-- Remplace le lien ci-dessous par le logo Bosch si tu l'as -->
                <img src="https://via.placeholder.com/100x50?text=Bosch" alt="Logo Bosch">
            </div>
        </section>
        <section id="contact">
            <h2>Contactez-nous</h2>
            <p>Téléphone : [Ton numéro]</p>
            <p>Email : [Ton email]</p>
            <p>Adresse : [Ton adresse]</p>
        </section>
    </div>
    <footer>
        <p>&copy; 2025 Essence Humaine. Tous droits réservés.</p>
    </footer>
</body>
</html>
