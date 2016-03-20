# Wiki - Network Pro

***

* **Wake On Lan** : Permet d'allumer un poste à distance.   
* **Scan Réseau** : Affiche l'état en temps réels des machines (Serveurs & Postes clients).   
 * http://tutoriels.pecaudchristopher.com/Tutoriel_ScannerIP_cs.php 
* **RDP** : Bureau à distance, permet de contrôler un serveur ou poste client à distance via une interface.  
* **USSF** : Logiciel qui vérifie si l'exécutable est possible en mode silencieux [Lien de téléchargement](http://www.softpedia.com/get/System/Launchers-Shutdown-Tools/Universal-Silent-Switch-Finder.shtml).
* **GET 32 OR 64 Bits Application** : http://ss64.com/ps/syntax-programs.html

* **Liste des applications installées sur des machines distantes en fonction de la version de l'OS** :+1:
Invoke-Command -cn computername1, computername2 -ScriptBlock {Get-ItemProperty HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | select DisplayName, Publisher, InstallDate }

Invoke-Command -cn computername1, computername2 -ScriptBlock {Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* | select DisplayName, Publisher, InstallDate }

// Local Machine :
Invoke-Command -ScriptBlock {Get-ItemProperty HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | select DisplayName, Publisher, InstallDate }

* **Dernier reboot de la machine courante** :
Get-CimInstance -ClassName win32_operatingsystem | select csname, lastbootuptime


* **Dernier reboot de machine distante** :
Invoke-Command -cn tsc-dc01, tsc-mail -ScriptBlock { Get-CimInstance -ClassName win32_operatingsystem | select csname, lastbootuptime }


* **Installer à distance** :
Pour lancer l'install sur plusieurs machines, procéder de la même façon en lançant un setup en mode silencieux avec Invoke-Command depuis un répertoire partagé.