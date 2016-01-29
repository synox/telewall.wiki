The installation consists of the following steps: 

 * Configure Cisco ATA
 * Copy python scripts
 * install and configure asterisk
 * install and configure apache2


# Configure ATA
## Quick installation
You should start with the configuration file `SPA232D_1.4.0.cfg` in the directory `ATA`. 

Connect your computer using ethernet with the ATA, use the port `ETHERNET`(yellow). Open the administration page at http://192.168.15.1 and login with the user `admin` and password `admin`. 

Navigate to “Administration”, “Config Management”, “Restore Configuration” und upload the file \cmdi{SPA232D_1.4.0.cfg}. 

## Manuall installation
There are many settings to configure. If you don't have spare time, you should use the quick installation. 

Connect your computer using ethernet with the ATA, use the port `ETHERNET`(yellow). Open the administration page at http://192.168.15.1 and login with the user `admin` and password `admin`. 


### Regional settings
Make the following configuration in “Voice”, “Regional” 

Miscellaneous: Caller ID Method = `ETSI FSK` (or you can try `ETSI DTMF` alternatively). 

### landline (PSTN)
Make the following configuration in “Voice, “PSTN” 

IP address of the asterisk SIP server and the login: 

- Proxy and Registration: Proxy = 192.168.15.50 
- Subscriber Information: User ID =   spa232d-pstn 
- Subscriber Information: Password =  spa232d-pstn

Call the IP 192.168.15.50 immediately: 
- Dial Plans: Dial Plan 1 = `(S0<:100@192.168.15.50>)` 

VoIP-To-PSTN Gateway Setup: VoIP Caller Default DP: none 
VoIP-To-PSTN Gateway Setup: Line 1 VoIP Caller DP: none 
\ataTableDesc{ Ausgehende Anrufe von Asterisk und Line 1 brauchen keinen Dialplan.}[6pt] 

PSTN-To-VoIP Gateway Setup: PSTN Caller Default DP: 1 
%		PSTN-To-VoIP Gateway Setup: VoIP Caller ID Pattern: * 
PSTN-To-VoIP Gateway Setup: Off Hook While Calling VoIP: no 
\ataTableDesc{Für eingehende Anrufe wird DialPlan 1 verwendet.  Während dem Verbindungsaufbau zu Asterisk wird das Telefon noch nicht abgenommen (“Off Hook”).} [6pt] 
% Eingehende Anrufe werden gefiltert, mit dem Stern werden alle zugelassen. Das erzwingt das Empfangen der Caller ID.


PSTN Timer Values: PSTN Answer Delay: 1 
PSTN Timer Values : PSTN Ring Thru Delay: 3 
\ataTableDesc{Anrufe werden mit 1 Sekunden Verzögerung über SIP abgewickelt, damit genügend Zeit zur Verfügung steht, um die Caller ID zu laden.
Erst nach 3 Sekunden würde das angeschlossene Telefon auf Line1 klingeln. Weil der Wert “PSTN Answer Delay” aber kleiner ist, kommt es gar nicht dazu.} [6pt] 

PSTN Disconnect Detection: Disconnect Tone: 425@-15,425@-15;4(.5/.5/1+2) 
\ataTableDesc{Muster des Besetzt-Tones der Swisscom\cite[Kapitel 13]{Swisscom:spec}} [6pt] 

International Settings: FXO Country Setting: Switzerland 
\bottomrule
\end{tabular}
\end{table}


### Telefon (Line 1)
Make the following configuration in “Voice, “Line 1” 

\nopagebreak
\begin{table}[H]
\centering
\begin{tabular}{l l l}
\toprule
\theader{Abschnitt}: \theader{Feld}: \theader{Wert}  
Proxy and Registration: Proxy:  192.168.15.50   
Subscriber Information: User ID:  spa232d-line1 
Subscriber Information: Password:  spa232d-line1
\ataTableDesc{ IP-Adresse des Asterisk-SIP Server und Login für Line 1}  [6pt] 

Dial Plan: Dial Plan: (*xx[0-9*\#].<:@192.168.15.50>|xx.<:@gw0>) 
\ataTableDesc{Abgehende Anrufe gehen direkt auf das Telefonnetz (gw0). Spezialfunktionen mit Stern gehen über SIP zu Asterisk.}[6pt]
\bottomrule
\end{tabular}
\end{table}

### Netzwerkeinstellungen
Make the following configuration in “Network Setup” 

\begin{table}[H]
\centering
\begin{tabular}{l l l p{0.3\linewidth}}
\toprule
\theader{Navigaton}: \theader{Feld}: \theader{Wert}: \theader{Begründung}  
Basic Setup: Network Service : Networking Service: NAT: Raspberry Pi ist in einem Subnetz. Dies ermöglicht die Verwendung einer fixen IP im Subnetz.    

Basic Setup: Time Settings: Time Zone:  GMT+01: Setzt die Zeit auf dem Telefon. 
\bottomrule
\end{tabular}
\end{table}


Navigieren Sie nach “Network Setup”, “Application”, “Port Forwarding”. Klicken Sie auf \button{Add Entry} um einen neuen Eintrag hinzufügen. Fügen Sie folgende zwei Einträge hinzu und drücken Sie jeweils auf \button{Submit}:



\begin{figure}[H]
\centering

\begin{minipage}[c]{0.48\textwidth}
\includegraphics[width=\textwidth]{res/ata-port-ssh}
\end{minipage}
\hfill
\begin{minipage}[c]{0.48\textwidth}
\includegraphics[width=\textwidth]{res/ata-port-http}
\end{minipage}

\caption{Die Port Forwarding Konfigurationen}
\end{figure}


### Administrationseinstellungen
Make the following configuration in “Administration” 

Navigieren Sie nach “Management”, “User List” und klicken Sie beim den Benutzer \cmdi{admin} rechts auf das Bleistift. Ändern Sie das Passwort von \cmdi{admin} zu \cmdi{telewall}.


Navigieren Sie nach “Management”, “Web Access Management” und aktivieren Sie “Remote Access” gemäss Abbildung \ref{remote-admin}.

\begin{figure}[H]
\centering
\includegraphics[width=0.6\textwidth]{res/ata-remote-access}
\caption{Remote Access Konfiguration}
\label{remote-admin}
\end{figure}

Mit “Remote Access” ist die ATA-Konfiguration auch über den Anschluss \cmdi{INTERNET} über den Port 8080 erreichbar. Normalerweise ist die Konfiguration auf den Anschluss \cmdi{ETHERNET} beschränkt.

### Kabel verbinden
Sie können die Kabel wieder wie im Kapitel \chapref{Geraeteverbinden} beschrieben verbinden.

Der ATA bezieht automatisch eine IP-Adresse per DHCP. Loggen Sie sich auf Ihrem Router ein, um die zugewiesene IP-Adresse zu sehen. Nutzen Sie diese IP-Adresse mit Port 8080 für die weitere Verwaltung.

