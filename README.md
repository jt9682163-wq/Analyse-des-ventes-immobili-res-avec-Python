# Analyse-des-ventes-immobilières-avec-Python
Projet d’analyse de données immobilières simulées avec Python (pandas, matplotlib). Le script calcule le chiffre d’affaires, le nombre de ventes, le prix moyen et les commissions, puis génère des visualisations simples pour illustrer les résultats.

# JEU DE DONNEES SIMULE (Ventes_Immobilere)

import pandas as pd

# Création du DataFrame
data = {
    "Agent": ["Aminata Sow", "Moussa Fall", "Aminata Sow", "Moussa Fall", "Aminata Sow", "Moussa Fall"],
    "Type_Bien": ["Studio", "Villa", "Studio", "Villa", "Villa", "Studio"],
    "Quartier": ["Médina", "Mermoz", "Ouakam", "Buakam", "Mermoz", "Ouakam"],
    "Statut": ["Vendu", "Disponible", "Vendu", "Vendu", "Disponible", "Vendu"],
    "Référence_Bien": ["B001", "B002", "B005", "B008", "B010", "B003"],
    "Prix_Vente": [45000, 52000, 1800000, 700000, 950000, 60000],
    "Commission_Agent": [5000, 7000, 40000, 15000, 25000, 8000],
    "Date_Vente": ["2026-05-12", "2026-06-03", "2026-06-15", "2026-07-02", "2026-07-20", "2026-08-05"]
}

df = pd.DataFrame(data)
print(df.head())

# Traitement et analyse des données

  Calcul du chiffre d'affaires total

ca_total = df["Prix_Vente"].sum()

 # Nombre de ventes

nb_ventes = df[df["Statut"] == "Vendu"].shape[0]

 # Prix moyen

prix_moyen = df["Prix_Vente"].mean()

# Commission totale

commission_totale = df["Commission_Agent"].sum()

# CA par bien vendu

ca_par_bien = df.groupby("Référence_Bien")["Prix_Vente"].sum().sort_values(ascending=False)

 # Ventes par agent

ventes_par_agent = df.groupby("Agent")["Prix_Vente"].sum()

Résumé global

print("CA Total:", ca_total, "FCFA")
print("Nombre de ventes:", nb_ventes)
print("Prix moyen:", round(prix_moyen, 2), "FCFA")
print("Commission totale:", commission_totale, "FCFA")
print("\nCA par bien vendu:\n", ca_par_bien)
print("\nVentes par agent:\n", ventes_par_agent)

# Visualisation avec Matplotlib

import matplotlib.pyplot as plt

# Graphique CA par bien
plt.figure(figsize=(8,4))
ca_par_bien.plot(kind='bar', color='orange')
plt.title("CA par bien vendu")
plt.xlabel("Référence du bien")
plt.ylabel("Chiffre d'affaires (FCFA)")
plt.show()

# Graphique ventes par agent
plt.figure(figsize=(6,4))
ventes_par_agent.plot(kind='pie', autopct='%1.1f%%', colors=['#1f77b4','#ff7f0e'])
plt.title("Répartition des ventes par agent")
plt.ylabel("")
plt.show()                                            
