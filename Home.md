# Willkommen zur ansible-collection-checkmk-how-tos Wiki / Welcome to the ansible-collection-checkmk-how-tos Wiki

## Deutsch

### Über dieses Projekt

Willkommen in der Wiki des Projekts [ansible-collection-checkmk-how-tos](https://github.com/bh2005/ansible-collection-checkmk-how-tos)! Dieses Repository bietet eine Sammlung von Anleitungen, die dir helfen, die [Checkmk Ansible Collection](https://github.com/Checkmk/ansible-collection-checkmk.general) effektiv zu nutzen. Unser Ziel ist es, Administratoren, Entwicklern und IT-Profis praktische, schrittweise Anleitungen zur Automatisierung von Checkmk-Konfigurationen bereitzustellen.

Die Anleitungen decken eine Vielzahl von Themen ab, darunter:
- Erstellung von Hostgruppen, Hosts und Ordnern.
- Verwaltung von Regeln und Ausfallzeiten.
- Einrichtung von verteiltem Monitoring.
- Integration in CI/CD-Pipelines.

Alle Anleitungen sind in Deutsch (`DE/`) und Englisch (`EN/`) verfügbar, um eine breite Zielgruppe zu erreichen.

### Erste Schritte

1. **Repository erkunden**:
   - Besuche das [Repository](https://github.com/bh2005/ansible-collection-checkmk-how-tos), um die verfügbaren Anleitungen zu durchstöbern.
   - Die Dateien sind in `DE/` (Deutsch) und `EN/` (Englisch) organisiert.
2. **Voraussetzungen**:
   - Stelle sicher, dass du Ansible und die Checkmk Ansible Collection installiert hast:
     ```bash
     ansible-galaxy collection install checkmk.general
     pip install netaddr
     ```
   - Du benötigst Zugang zu einem Checkmk-Server sowie die entsprechenden Automatisierungs-Credentials (`automation_user` und `automation_secret`).
3. **Eine Anleitung nutzen**:
   - Wähle eine Anleitung (z. B. [HowTo_Create_Groups_with_Checkmk_Ansible](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/DE/HowTo_Create_Groups_with_Checkmk_Ansible.md)).
   - Folge den Schritt-für-Schritt-Anweisungen, um deine Checkmk-Umgebung zu konfigurieren.
4. **Beitragen**:
   - Möchtest du eine neue Anleitung erstellen, eine bestehende verbessern oder einen Fehler melden? Lies unsere [Mitwirkungsrichtlinien](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/CONTRIBUTING.md).
   - Beachte auch unseren [Verhaltenskodex](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/CODE_OF_CONDUCT.md), um eine respektvolle Zusammenarbeit zu gewährleisten.

### Weitere Ressourcen

- **Offizielle Checkmk-Dokumentation**: [Checkmk User Guide](https://docs.checkmk.com/)
- **Checkmk Ansible Collection**: [GitHub-Repository](https://github.com/Checkmk/ansible-collection-checkmk.general)
- **Fragen oder Feedback**: Öffne ein [Issue](https://github.com/bh2005/ansible-collection-checkmk-how-tos/issues) oder kontaktiere die Maintainer unter [bh2005@example.com](mailto:bh2005@example.com) (bitte ersetze dies durch die tatsächliche Kontakt-E-Mail).

### Warum dieses Projekt?

Die Checkmk Ansible Collection ermöglicht die Automatisierung komplexer Monitoring-Aufgaben, aber die Einrichtung kann für Anfänger herausfordernd sein. Dieses Projekt bietet klare, praxisnahe Anleitungen, um den Einstieg zu erleichtern und Best Practices zu fördern. Deine Beiträge helfen, diese Ressource für die gesamte Checkmk-Community zu verbessern!

---

## English

### About This Project

Welcome to the Wiki for the [ansible-collection-checkmk-how-tos](https://github.com/bh2005/ansible-collection-checkmk-how-tos) project! This repository provides a collection of guides to help you effectively use the [Checkmk Ansible Collection](https://github.com/Checkmk/ansible-collection-checkmk.general). Our goal is to provide administrators, developers, and IT professionals with practical, step-by-step instructions for automating Checkmk configurations.

The guides cover a wide range of topics, including:
- Creating host groups, hosts, and folders.
- Managing rules and downtimes.
- Setting up distributed monitoring.
- Integrating with CI/CD pipelines.

All guides are available in German (`DE/`) and English (`EN/`) to reach a broad audience.

### Getting Started

1. **Explore the Repository**:
   - Visit the [repository](https://github.com/bh2005/ansible-collection-checkmk-how-tos) to browse available guides.
   - Files are organized in `DE/` (German) and `EN/` (English).
2. **Prerequisites**:
   - Ensure you have Ansible and the Checkmk Ansible Collection installed:
     ```bash
     ansible-galaxy collection install checkmk.general
     pip install netaddr
     ```
   - You need access to a Checkmk server and the corresponding automation credentials (`automation_user` and `automation_secret`).
3. **Use a Guide**:
   - Select a guide (e.g., [HowTo_Create_Groups_with_Checkmk_Ansible](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/EN/HowTo_Create_Groups_with_Checkmk_Ansible.md)).
   - Follow the step-by-step instructions to configure your Checkmk environment.
4. **Contribute**:
   - Want to create a new guide, improve an existing one, or report an issue? Read our [Contributing Guidelines](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/CONTRIBUTING.md).
   - Please also review our [Code of Conduct](https://github.com/bh2005/ansible-collection-checkmk-how-tos/blob/main/CODE_OF_CONDUCT.md) to ensure respectful collaboration.

### Additional Resources

- **Official Checkmk Documentation**: [Checkmk User Guide](https://docs.checkmk.com/)
- **Checkmk Ansible Collection**: [GitHub Repository](https://github.com/Checkmk/ansible-collection-checkmk.general)
- **Questions or Feedback**: Open an [issue](https://github.com/bh2005/ansible-collection-checkmk-how-tos/issues) or contact the maintainers at [bh2005@example.com](mailto:bh2005@example.com) (please replace with the actual contact email).

### Why This Project?

The Checkmk Ansible Collection enables automation of complex monitoring tasks, but setting it up can be challenging for beginners. This project provides clear, practical guides to simplify onboarding and promote best practices. Your contributions help improve this resource for the entire Checkmk community!
