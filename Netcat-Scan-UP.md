import csv
import subprocess
import re
from multiprocessing import Pool
from datetime import datetime

# Informations d'auteur et licence
__author__ = "Doomer"
__copyright__ = "Copyright 2024, Doomer https://github.com/hda-offsec"
__license__ = "Utilisation libre avec attribution - Vous pouvez utiliser, modifier et distribuer ce script, mais vous devez citer l'auteur d'origine."
__date__ = 14/0/2024


# Demander à l'utilisateur l'adresse IP et la plage de ports à scanner
ip = input("Entrez l'adresse IP à scanner : ")
start_port = int(input("Entrez le port de départ : "))
end_port = int(input("Entrez le port de fin : "))

# Fichier de sortie CSV
output_file = "udp_scan_results.csv"

def scan_udp_port(port):
    """Fonction pour scanner un port UDP et renvoyer le statut et le service."""
    result = subprocess.run(
        ["nc", "-nvv", "-u", "-z", "-w", "1", ip, str(port)],
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True
    )

    # Debugging: Afficher la sortie brute de stderr
    print(f"DEBUG: Port {port} stderr output:\n{result.stderr}")

    service_info = "UNKNOWN"
    lines = result.stderr.splitlines()

    for line in lines:
        if f"{port}" in line and "open" in line:
            # Chercher le deuxième ensemble de parenthèses après l'IP et le port
            parts = line.split()
            if len(parts) > 3:
                service_candidate = parts[3]  # Le service potentiel se trouve à cet endroit
                if service_candidate.startswith("(") and service_candidate.endswith(")"):
                    service_info = service_candidate[1:-1]  # Retirer les parenthèses
            break

    if "open" in result.stderr:
        return (port, "Open", service_info)
    elif "Connection refused" in result.stderr:
        return (port, "Closed", "No Service")
    else:
        return (port, "Filtered/No Response", "No Service")

if __name__ == '__main__':
    # Créer et ouvrir le fichier CSV
    with open(output_file, mode="w", newline="") as file:
        writer = csv.writer(file)
        # Écrire l'en-tête
        writer.writerow(["IP", "Port", "Status", "Service"])

        # Utilisation de multiprocessing pour paralléliser les scans
        pool = Pool(processes=10)  # Nombre de processus en parallèle
        ports = range(start_port, end_port + 1)

        # Démarrer le scan en parallèle
        results = pool.map(scan_udp_port, ports)

        # Écrire les résultats dans le fichier CSV
        for port, status, service in results:
            print(f"Port {port}: {status} ({service})")
            writer.writerow([ip, port, status, service])

    print(f"Scan UDP terminé. Les résultats sont enregistrés dans {output_file}.")
