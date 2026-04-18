# resume

%-------------------------
% Example Candidate - Network Engineering / NOC Version
%-------------------------

\documentclass[letterpaper,11pt]{article}

\usepackage{latexsym}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage[usenames,dvipsnames]{color}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage[english]{babel}
\usepackage{tabularx}
\usepackage[T1]{fontenc}
\usepackage{lmodern}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

% Margins
\addtolength{\oddsidemargin}{-0.5in}
\addtolength{\evensidemargin}{-0.5in}
\addtolength{\textwidth}{1.0in}
\addtolength{\topmargin}{-.5in}
\addtolength{\textheight}{1.0in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0in}

\titleformat{\section}{
  \vspace{-10pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-6pt}]

\newcommand{\resumeItem}[1]{
  \item\small{{#1 \vspace{-1pt}}}
}

\newcommand{\resumeSubheading}[4]{
  \vspace{-2pt}
  \item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small#3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-4pt}
}

\newcommand{\resumeProjectHeading}[2]{
    \vspace{-2pt}
    \item
    \begin{tabular*}{0.97\textwidth}{l@{\extracolsep{\fill}}r}
      \large#1 & #2 \\
    \end{tabular*}\vspace{-4pt}
}

\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=0.15in, label={}]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}\vspace{-16pt}}

\newcommand{\resumeItemListStart}{\begin{itemize}[leftmargin=0.18in, label=\textbullet, itemsep=-1pt, topsep=0pt]}
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{-2pt}}

\begin{document}

%----------HEADING----------
\begin{center}
    \textbf{\Huge Daniel Carter} \\ \vspace{2pt}
    \small US Citizen $|$ (555) 742-1938 $|$ \href{mailto:daniel.carter.dev@gmail.com}{\underline{daniel.carter.dev@gmail.com}} $|$ \href{https://www.linkedin.com/in/daniel-carter-tech}{\underline{linkedin.com/in/daniel-carter-tech}} $|$ \href{https://github.com/dcarter-net}{\underline{github.com/dcarter-net}}
\end{center}

%-----------EXPERIENCE-----------
\section{EXPERIENCE}
\resumeSubHeadingListStart

\resumeSubheading
{TechWave Solutions}{San Diego, CA}
{Network Operations Intern}{Feb 2025 -- Sep 2025}
\resumeItemListStart
\resumeItem{Monitored network performance across enterprise systems using NOC dashboards and alerting tools.}
\resumeItem{Assisted in incident response by identifying outages, analyzing logs, and escalating critical events.}
\resumeItem{Automated alert filtering scripts using Python to reduce false positives by 30\%.}
\resumeItemListEnd

\resumeSubheading
{City of San Diego IT Department}{San Diego, CA}
{IT Support Specialist}{Oct 2023 -- Jan 2025}
\resumeItemListStart
\resumeItem{Resolved hardware, software, and network connectivity issues for 40+ users daily.}
\resumeItem{Configured and deployed workstations, printers, and network devices across multiple offices.}
\resumeItem{Maintained documentation in ticketing systems and supported escalation to network engineers.}
\resumeItemListEnd

\resumeSubheading
{STEM Forward Initiative}{San Diego, CA}
{Technology Mentor}{Jun 2022 -- Aug 2023}
\resumeItemListStart
\resumeItem{Guided students through hands-on labs covering networking fundamentals and cybersecurity basics.}
\resumeItem{Provided mentorship on career paths in IT, networking, and cloud technologies.}
\resumeItemListEnd

\resumeSubHeadingListEnd

%-----------PROJECTS-----------
\section{PROJECTS}
\resumeSubHeadingListStart

\resumeProjectHeading
{\textbf{Cloud-Based SIEM Monitoring Lab} $|$ \emph{AWS, Splunk, Linux}}{}
\resumeItemListStart
\resumeItem{Deployed a centralized logging environment using AWS EC2 and Splunk.}
\resumeItem{Collected and analyzed system logs from multiple virtual machines.}
\resumeItem{Created dashboards to visualize failed login attempts and suspicious activity.}
\resumeItem{Developed alert rules to detect brute-force attacks and abnormal traffic patterns.}
\resumeItemListEnd

\resumeProjectHeading
{\textbf{Enterprise Network Simulation} $|$ \emph{Cisco Packet Tracer, VLANs, OSPF, STP}}{}
\resumeItemListStart
\resumeItem{Built a simulated enterprise network with segmented VLAN architecture.}
\resumeItem{Configured dynamic routing using OSPF between routers and switches.}
\resumeItem{Implemented redundancy using spanning tree protocols and link aggregation.}
\resumeItem{Configured DHCP and DNS services for internal network functionality.}
\resumeItemListEnd

\resumeSubHeadingListEnd

%-----------CERTIFICATIONS-----------
\section{CERTIFICATIONS}
\begin{itemize}[leftmargin=0.15in, label={}, topsep=-4pt]
\small{\item{
\textbf{Cisco:} CCNA $|$ \textbf{CompTIA:} Network+, Security+ $|$ \textbf{Microsoft:} Azure Fundamentals (AZ-900)
}}
\end{itemize}

%-----------EDUCATION-----------
\section{EDUCATION}
\resumeSubHeadingListStart

\resumeSubheading
{San Diego State University}{San Diego, CA}
{B.S. Information Systems}{Expected 2026}

\resumeSubheading
{San Diego Mesa College}{San Diego, CA}
{A.S. Computer Science}{2023}

\resumeSubHeadingListEnd

%-----------LEADERSHIP-----------
\section{LEADERSHIP}
\resumeSubHeadingListStart

\resumeProjectHeading
{\textbf{NetBuilders Club} $|$ \emph{Founder \& Mentor}}{Jan 2024 -- Present}
\resumeItemListStart
\resumeItem{Founded a student-led networking group focused on CCNA preparation and lab practice.}
\resumeItem{Organized weekly workshops on subnetting, routing, and network troubleshooting.}
\resumeItem{Helped multiple members pass certification exams and secure entry-level IT roles.}
\resumeItemListEnd

%-----------TECHNICAL SKILLS-----------
\section{TECHNICAL SKILLS}
\begin{itemize}[leftmargin=0.15in, label={}, topsep=-4pt]
\small{\item{
\textbf{Networking:} TCP/IP, VLANs, OSPF, STP, Subnetting, DNS, DHCP, VPNs \\
\textbf{Security:} ACLs, Firewalls, SIEM Monitoring, Incident Response \\
\textbf{Tools:} Wireshark, Cisco Packet Tracer, Splunk, Active Directory, AWS \\
\textbf{Scripting:} Python, Bash, Linux
}}
\end{itemize}

\end{document}
