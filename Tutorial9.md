## Task 1
### • Function: Protect; Category: PR-AA; Sub-category: PR.AA-05; only certain people should be able to see sensitive information/access to security for the center
### • Function: Protect; Category: PR.DS; Sub-category: PR.DS-11; the servers are not on a cloud, so if they are damaged they need backups to restore the servers
### • Function: Detect; Category: DE.CM; Sub-category: DE.CM-01; networks need to remain monitored to find if anyone has access who shouldnt/if the system is compromised
### • Function: Detect; Category: DE.AE; Sub-category: DE.AE-02; can determine if the computers or other local devices were accessed at times or accessing things they shouldnt

## Task 2 (Charts are pasted from ChatGPT to shorten time to create the charts)
### Asset ID	Asset	Storage location	Classification	CIA Protection
## 1
### DAT-01	Member names and contact details	Local server	Confidential	C, I
### DAT-02	Membership records	Local server	Confidential	C, I, A
### DAT-03	Class bookings	Local server	Internal	I, A
### DAT-04	Customer payment transaction records	Cloud payment service	Restricted	C, I, A
### DAT-05	Security camera recordings	Network video recorder	Confidential	C, I, A
### DAT-06	Keycard access records	Keycard system	Confidential	C, I
### DAT-07	Member record backups	Backup storage	Confidential	C, I, A
### DAT-08	Staff login credentials	Authentication systems	Restricted	C, I
### DAT-09	Network configuration records	Router/firewall	Restricted	C, I, A

## 2
### ID	Asset	Serial number	Location
### HW-01	Reception computer 1	PC-10001	Reception
### HW-02	Reception computer 2	PC-10002	Reception
### HW-03	Local server	SRV-10001	Server room
### HW-04	Router/firewall	RTR-10001	Server room
### HW-05	Network switch	SW-10001	Server room
### HW-06	Wireless access point	AP-10001	Gym
### HW-07	Security camera 1	CAM-10001	Reception
### HW-08	Security camera 2	CAM-10002	Gym floor
### HW-09	Network video recorder	NVR-10001	Server room
### HW-10	Keycard reader	KC-10001	Main entrance
### HW-11	Keycard controller	KCC-10001	Server room
### HW-12	Backup storage device	BK-10001	Secure storage

## 3
##3. Software assets
### Asset ID	Software	Example version	Purpose
### SW-01	Windows 11 Pro	25H2	Reception computers
### SW-02	Windows Server	2025	Local server operations
### SW-03	Membership management software	2.0	Managing member records
### SW-04	Class booking software	1.5	Managing class reservations
### SW-05	Microsoft Defender	Automatically updated	Malware protection
### SW-06	Firewall firmware	3.0	Network security
### SW-07	CCTV management software	2.1	Managing security recordings
### SW-08	Keycard management software	1.4	Managing member access
### SW-09	Backup software	3.2	Backing up member records
### SW-10	Web browser	Automatically updated	Accessing cloud payment services

##4. Network assets
### Asset ID	Asset	IP address or subnet	Purpose
### NET-01	Router/firewall	192.168.10.1	Network protection
### NET-02	Network switch	192.168.10.2	Connecting equipment
### NET-03	Reception computer 1	192.168.10.10	Reception operations
### NET-04	Reception computer 2	192.168.10.11	Reception operations
### NET-05	Local server	192.168.10.20	Member data storage
### NET-06	Staff Wi-Fi	192.168.20.0/24	Staff network access
### NET-07	Guest Wi-Fi	192.168.30.0/24	Member internet access
### NET-08	Network video recorder	192.168.40.10	Security recordings
### NET-09	Security camera 1	192.168.40.11	Surveillance
### NET-10	Security camera 2	192.168.40.12	Surveillance
### NET-11	Keycard controller	192.168.50.10	Physical access control

##5. Personnel assets
### Asset ID	Personnel	Example ID	Responsibility
### PER-01	Gym manager	EMP-001	Business operations and management
### PER-02	Receptionist 1	EMP-002	Memberships and payments
### PER-03	Receptionist 2	EMP-003	Memberships and class bookings
### PER-04	Fitness instructor	EMP-004	Managing fitness classes
### PER-05	IT administrator	EMP-005	Maintaining IT systems and security
### PER-06	Security personnel	EMP-006	Monitoring physical security

### 6. Service assets
### Asset ID	Service	Provider	Purpose
### SVC-01	Internet service	Internet service provider	Internet connectivity
### SVC-02	Cloud payment service	Third-party payment provider	Processing membership payments
### SVC-03	Membership management service	Internal	Managing member accounts
### SVC-04	Class booking service	Internal	Scheduling fitness classes
### SVC-05	Backup and recovery service	Internal	Recovering lost information
### SVC-06	CCTV monitoring service	Internal	Physical security monitoring
### SVC-07	Keycard access service	Internal	Controlling entry to the gym
### SVC-08	IT maintenance service	Internal or third-party	Maintaining equipment and software

## Task 4 (Charts are pasted from ChatGPT to shorten time to create the charts)
### Risk register
### ID	Asset	Threat	Vulnerability	Likelihood	Impact	Score	Risk
### R01	Local server	Ransomware	Outdated software	4	5	20	Critical
### R02	Member information	Data theft	Weak access controls	4	5	20	Critical
### R03	Reception computers	Phishing	Lack of staff training	4	4	16	High
### R04	Guest Wi-Fi	Unauthorized network access	Lack of network segmentation	4	5	20	Critical
### R05	Cloud payment service	Third-party cyberattack	Dependence on external provider	3	5	15	High
### R06	Router/firewall	Network intrusion	Outdated firmware	3	5	15	High
### R07	Security cameras	Unauthorized surveillance	Default passwords	3	4	12	High
### R08	Keycard system	Unauthorized physical entry	Unrevoked keycards	3	4	12	High
### R09	Backup storage	Data loss	Untested or unprotected backups	3	5	15	High
### R10	Network switch	Hardware failure	Single point of failure	2	4	8	Medium
### R11	Class bookings	Accidental deletion	Human error	3	3	9	Medium
### R12	Internet service	Service outage	No backup connection	3	4	12	High

###Risk mitigation
### Risk ID	Recommended security control
### R01	Install security updates, use endpoint protection and maintain offline backups.
### R02	Implement role-based access controls, encryption and multifactor authentication.
### R03	Provide cybersecurity awareness and phishing training.
### R04	Separate guest Wi-Fi from internal systems using VLANs and firewall rules.
### R05	Review the payment provider's security practices and establish a contingency plan.
### R06	Update firewall firmware and monitor network logs.
### R07	Change default passwords and isolate security cameras.
### R08	Immediately deactivate lost, stolen or expired keycards.
###R 09	Encrypt backups, maintain separate copies and regularly test recovery.
### R10	Maintain replacement equipment and a recovery procedure.
### R11	Restrict deletion permissions and maintain recoverable backups.
### R12	Establish a backup internet connection or offline operating procedures.
 
### How this connects to Task 1
### NIST objective	Associated risks
### PR.AA-05 – Access control	R02, R07, R08
### PR.DS-11 – Backups	R01, R09, R11
### DE.CM-01 – Network monitoring	R04, R06, R07
### DE.AE-02 – Event analysis	R01, R02, R03, R08
