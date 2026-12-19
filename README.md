# Anthony Byamugisha

```python
class AnthonyByamugisha:

    def __init__(self):
        self.name = "Anthony Byamugisha"
        self.role = "Computer Science Student | Security, Data & Software"
        self.headline = "Computer Science, Makerere University · Security, data and software"
        self.education = "BSc Computer Science @ Makerere University (2024-2027) — First Class Standing"
        self.location = "Kampala, Uganda"
        self.availability = "Open to graduate trainee roles across technology, data and risk"

        self.focus = [
            "Cybersecurity",
            "Security Operations (SOC)",
            "Threat Detection & Incident Response",
            "SIEM & Log Analysis",
            "Network Security",
            "Power BI & Data Visualization"
        ]

        self.other_focus = [
            "Cloud Security",
            "AI Security"
        ]

    # Current Journey
    def currently_learning(self):
        return [
            "CompTIA Security+ (SY0-701)",
            "Security Information & Event Management (SIEM)",
            "Threat Hunting",
            "Digital Forensics",
            "Applied AI for Cybersecurity",
            "Cryptology and Coding Theory",
            "Active Directory"
        ]

    # Experience
    def experience(self):
        return {
            "Information Security Assurance Intern — Centenary Bank (Jun 2026 - Aug 2026)": [
                "Built Power BI pages tracking open vulnerabilities by severity and status for the information security team.",
                "Used general status categories, severity levels, cards, charts, slicers and tables so dashboards supported monitoring without exposing confidential vulnerability records.",
                "Contributed to cybersecurity monitoring, analysis and reporting across the assurance team."
            ],
            "Student Teacher — Buddo Secondary School (Mar 2024 - Aug 2024)": [
                "Taught A-level Physics and Mathematics, simplifying complex concepts to build student understanding.",
                "Assessed and graded student exams under teacher guidance, sharpening assessment and feedback capability."
            ]
        }

    # Core Strengths
    def strengths(self):
        return [
            "Security Analysis",
            "Threat Investigation",
            "Analytical Problem Solving",
            "Data Analysis",
            "Data-driven Decision Making",
            "Quick Learner",
            "Team Player",
            "Cross-functional Collaboration",
            "Power BI",
            "Power Automate"
        ]

    # Technical Stack
    def tech_stack(self):
        return {
            "Programming Languages": [
                "Python",
                "SQL"
            ],
            "Operating Systems": [
                "Linux",
                "Windows"
            ],
            "Cybersecurity": [
                "SIEM",
                "Network Security",
                "Threat Detection",
                "Incident Response"
            ],
            "Databases": [
                "MySQL"
            ],
            "Data & BI": [
                "Power BI",
                "Microsoft Excel",
                "Pandas",
                "NumPy"
            ],
            "Frameworks": [
                "Django"
            ],
            "Cloud": [
                "AWS",
                "Azure"
            ],
            "Tools": [
                "Microsoft Power Automate",
                "Git",
                "GitHub",
                "VS Code"
            ]
        }

    # Areas of Exposure
    def areas_of_exposure(self):
        return {
            "Machine Learning & AI": [
                "Model training",
                "Data preprocessing",
                "Prediction & evaluation"
            ],
            "Cloud Computing": [
                "AWS",
                "Azure"
            ],
            "Mobile App Development": [
                "Flutter",
                "Android"
            ],
            "Backend Development": [
                "Django",
                "Python",
                "MySQL"
            ],
            "Data Analysis": [
                "Excel",
                "Power BI",
                "Pandas",
                "NumPy"
            ],
            "Workflow Automation": [
                "Power Automate"
            ]
        }

    # Certifications & Courses
    def certifications(self):
        return {
            "Vendor Certifications": {
                "Cisco Introduction to Networks": "Certified (Sep 2025)",
                "CompTIA Security+ (SY0-701)": "In Progress (2026)",
                "CompTIA CySA+": "Planned (2026)",
                "Splunk Core Certified User": "Planned (2026)"
            },
            "Completed Courses": [
                "CompTIA Security+ Cert Prep — LinkedIn Learning",
                "Cyber Security Awareness — HP LIFE",
                "Cyber Security in Finance — SimpliLearn",
                "Soft Skills — BrighterMonday",
                "Intro to Splunk — Splunk",
                "Online Security and Privacy — DisasterReady",
                "Introduction to ITIL® V4 — SimpliLearn",
                "Python Programming — OneRoadmap",
                "SQL — OneRoadmap",
                "Data Science and Analytics — HP"
            ]
        }

    # Featured Projects
    def projects(self):
        return {
            "SIEM Home Lab":
                "Wazuh SIEM home lab with the indexer deployed on AWS and the Wazuh agent running on my laptop, used for log monitoring and threat detection practice.",

            "System Vulnerability Tracker":
                "Power BI dashboard pages for high-level vulnerability monitoring, using status categories, severity levels, cards, charts, slicers and tables without exposing confidential vulnerability records. (Confidential — details on request)",

            "AutoInsight":
                "Business Intelligence platform for automated analytics, reporting and data quality insights.",

            "Banking Power BI Dashboards":
                "Interactive Power BI dashboards for executive reporting, CIB/RIB analytics and channel performance. (Confidential — details on request)"
        }


me = AnthonyByamugisha()
