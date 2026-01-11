<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Boutique AliExpress - Dropshipping</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; background: #f8f9fa; }
    header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 1rem; text-align: center; }
    .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
    .produits { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
    .produit { background: white; border-radius: 10px; padding: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); transition: transform 0.3s; }
    .produit:hover { transform: translateY(-5px); }
    .produit img { width: 100%; height: 200px; object-fit: cover; border-radius: 8px; }
    .prix { font-size: 1.8em; color: #e74c3c; font-weight: bold; margin: 10px 0; }
    button { background: #28a745; color: white; border: none; padding: 12px 24px; border-radius: 5px; cursor: pointer; font-size: 1rem; width: 100%; }
    button:hover { background: #218838; }
    #panier { background: white; margin-top: 30px; padding: 20px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); display: none; }
    #total { font-size: 1.5em; color: #28a745; text-align: center; margin-top: 20px; }
    footer { text-align: center; padding: 20px; color: #666; margin-top: 40px; }
    @media (max-width: 768px) { .produits { grid-template-columns: 1fr; } }
  </style>
</head>
<body>
  <header>
    <h1>🛒 Ma Boutique AliExpress</h1>
    <p>Produits tendance • Livraison 15-30 jours</p>
  </header>

  <div class="container">
    <div class="produits" id="produits">
      <div class="produit" data-id="1" data-prix="19.99">
        <img src="https://images.unsplash.com/photo-1518709268805-4e9042af2176?w=300" alt="Chargeur rapide">
        <h3>Chargeur Rapide 65W</h3>
        <p>Compatible iPhone/Samsung. Ultra compact !</p>
        <div class="prix">19,99€</div>
        <button onclick="ajouterPanier(1,'Chargeur Rapide 65W',19.99)">Ajouter au panier</button>
      </div>
      <div class="produit" data-id="2" data-prix="29.99">
        <img src="https://images.unsplash.com/photo-1610945262588-8f0e3167ec49?w=300" alt="Écouteurs TWS">
        <h3>Écouteurs Sans Fil</h3>
        <p>Bluetooth 5.0 • 20h autonomie • Étui charge</p>
        <div class="prix">29,99€</div>
        <button onclick="ajouterPanier(2,'Écouteurs Sans Fil',29.99)">Ajouter au panier</button>
      </div>
      <div class="produit" data-id="3" data-prix="14.99">
        <img src="https://images.unsplash.com/photo-1572635196237-14b3f281503f?w=300" alt="Support téléphone">
        <h3>Support Voiture Universel</h3>
        <p>360° rotation • Fixation aération • Stable</p>
        <div class="prix">14,99€</div>
        <button onclick="ajouterPanier(3,'Support Voiture',14.99)">Ajouter au panier</button>
      </div>
    </div>

    <div id="panier">
      <h2>🛍️ Panier (<span id="nbArticles">0</span>)</h2>
      <div id="contenuPanier"></div>
      <div id="total">Total: 0,00€</div>
      <br>
      <button onclick="checkout()" style="background:#007bff;font-size:1.2em;">Payer maintenant 🚀</button>
      <p style="font-size:0.9em;color:#666;margin-top:10px;">
        ✅ Stripe/PayPal • Livraison France 15-30j • Satisfait ou remboursé
      </p>
    </div>
  </div>

  <footer>
    © 2026 Ma Boutique - Dropshipping AliExpress | <a href="#" onclick="viderPanier()">Vider panier</a>
  </footer>

  <script>
    let panier = JSON.parse(localStorage.getItem('panier')) || [];

    function sauvegarderPanier() {
      localStorage.setItem('panier', JSON.stringify(panier));
    }

    function ajouterPanier(id, nom, prix) {
      const produit = panier.find(p => p.id === id);
      if(produit) {
        produit.qte++;
      } else {
        panier.push({id, nom, prix, qte:1});
      }
      majPanier();
      document.getElementById('panier').style.display = 'block';
      sauvegarderPanier();
    }

    function majPanier() {
      let contenu = '';
      let total = 0;
      let nb = 0;
      panier.forEach(item => {
        contenu += `<div style="display:flex;justify-content:space-between;padding:10px 0;">
          <span>${item.nom} x${item.qte}</span>
          <span>${(item.prix*item.qte).toFixed(2)}€</span>
        </div>`;
        total += item.prix*item.qte;
        nb += item.qte;
      });
      document.getElementById('contenuPanier').innerHTML = contenu;
      document.getElementById('nbArticles').textContent = nb;
      document.getElementById('total').textContent = `Total: ${total.toFixed(2)}€`;
    }

    function checkout() {
      if(panier.length===0) return alert('Panier vide !');
      alert(`✅ COMMANDE VALIDÉE ! Total: ${document.getElementById('total').textContent}\n\nProduits: ${panier.map(p=>p.nom+' x'+p.qte).join(', ')}`);
      viderPanier();
    }

    function viderPanier() {
      panier = [];
      majPanier();
      document.getElementById('panier').style.display='none';
      sauvegarderPanier();
    }

    // Au chargement de la page, affiche le panier si localStorage contient des produits
    if(panier.length>0) document.getElementById('panier').style.display='block';
    majPanier();
  </script>
</body>
</html>
