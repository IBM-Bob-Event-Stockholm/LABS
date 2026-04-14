# IBM Bob - Client Engineering EMEA Repository

Welcome to the **IBM Bob Client Engineering EMEA** repository! This repository contains hands-on workshops and practical examples designed for **IBM Early Access Bob Program** participants and client kick-off workshops.

## About IBM Bob

IBM Bob is an AI-powered coding assistant that helps developers understand, evolve, and maintain complex codebases across multiple programming languages and domains. Bob combines deep code understanding with agentic AI capabilities to accelerate software development, modernization, and maintenance tasks.

## Repository Purpose

This repository serves as a comprehensive resource for:
- **Client Kick-Off Workshops**: Ready-to-use workshop materials for IBM Client Engineering engagements
- **Early Access Program**: Hands-on examples demonstrating Bob's capabilities across different industries and technologies
- **Best Practices**: Real-world scenarios showing how to leverage Bob for code understanding, migration, and automated recovery

## Available Workshops & LABs

### 1. AI-Assisted Pipeline Recovery (Python/Bash)
**Duration**: 35-50 minutes | **Level**: Intermediate

Demonstrates self-healing data pipelines using IBM Bob CLI for automated error recovery and diagnosis.

**Key Features**:
- Automated pipeline failure recovery
- AI-powered root cause analysis
- Schema mismatch detection and fixing
- Database migration scenarios (SQLite → JSON, Schema Evolution, Full ETL)
- Production-ready safety mechanisms

**Workshop Parts**:
- [Part 1: Self-Healing Pipelines](LABs/AI-Assisted%20Pipeline%20Recovery/WORKSHOP-part1.md) (15-20 min)
- [Part 2: Data Migration Scenarios](LABs/AI-Assisted%20Pipeline%20Recovery/WORKSHOP-part2.md) (20-30 min)

**Use Cases**:
- DevOps automation
- Data pipeline maintenance
- ETL process recovery
- Schema drift handling

**Technologies**: Python, Bash, SQLite, CSV processing, IBM Bob CLI

---

### 2. Automotive Embedded Systems (C++)
**Duration**: 60-90 minutes | **Level**: Advanced

Real-world embedded software analysis using the TinyGPS Arduino library as a case study.

**Key Features**:
- Deep embedded C++ code understanding
- Architecture diagram generation
- Safety and correctness analysis
- Performance optimization for constrained environments
- Legacy code evolution and migration

**Workshop Parts**:
- [Part 1: IDE-Based Analysis](LABs/Automotive%20%28C%2B%2B%29/WORKSHOP-part1-IDE.md)
- [Part 2: CLI-Based Workflows](LABs/Automotive%20%28C%2B%2B%29/WORKSHOP-part2-CLI.md)

**Use Cases**:
- Automotive ECU software analysis
- Embedded systems modernization
- GPS/NMEA protocol parsing
- Real-time system understanding
- Safety-critical code review

**Technologies**: C++, Arduino, Embedded Systems, NMEA protocols

---

### 3. Banking Industry (Python + React with Carbon Design)
**Duration**: 90-120 minutes | **Level**: Intermediate to Advanced

Core banking system architecture analysis and modern UI development with IBM Carbon Design System.

**Key Features**:
- Core banking API architecture understanding
- Transaction processing logic analysis
- Modern React UI development with Carbon components
- Security vulnerability detection and remediation
- Full-stack application development

**Workshop Parts**:
- [Part 1: Architecture & Code Understanding](LABs/Banking%20Industry%20%28Python%20and%20React%20with%20Carbon%29/WORKSHOP-part1-IDE.md)
- [Part 2: Building Carbon React Applications](LABs/Banking%20Industry%20%28Python%20and%20React%20with%20Carbon%29/WORKSHOP-part2-IDE.md)
- [Part 3: Security & Code Quality](LABs/Banking%20Industry%20%28Python%20and%20React%20with%20Carbon%29/WORKSHOP-part3-IDE.md)

**Use Cases**:
- Financial services application development
- Core banking system modernization
- REST API design and documentation
- Secure transaction processing
- Enterprise UI development

**Technologies**: Python, FastAPI, React, IBM Carbon Design System, SQLite

---

### 4. IBM i Application Modernization (RPG/SQL/React)
**Duration**: 60 minutes (4x15 min labs) | **Level**: Beginner

Three focused labs demonstrating IBM i modernization using the SAMCO order management system.

**Key Features**:
- RPG Fixed-to-Free format conversion
- Legacy code understanding and documentation
- RLA to SQL conversion with JOINs
- Modern web UI development with Carbon Design
- Green screen to web migration

**Workshop Parts**:
- [Lab 1: RPG Documentation & Fixed-to-Free](LABs/IBM-i-Application-Modernization-with-Bob/lab1-rpg-documentation-fixed-to-free.md) (15 min)
- [Lab 2: UI Modernization with React & Carbon](LABs/IBM-i-Application-Modernization-with-Bob/lab2-ui-modernization-react-carbon.md) (15 min)
- [Lab 3: DDS to SQL & RLA Refactoring](LABs/IBM-i-Application-Modernization-with-Bob/lab3-dds-to-sql-rla-refactoring.md) (15 min)
- [Lab 4: Get started with IBM i MCP, IBM i modes & Bob](LABs/IBM-i-Application-Modernization-with-Bob/lab4-ibmi-mcp-mode.md) (15 min)

**Use Cases**:
- IBM i/AS400 application modernization
- Legacy RPG code conversion
- Green screen to web migration
- Database access modernization
- Incremental modernization strategy

**Technologies**: RPG, SQL, DDS, React, IBM Carbon Design System, IBM i

---

## Coming Soon

We are actively developing additional workshops covering:

- **Java Enterprise Applications**: Spring Boot, microservices, and cloud-native patterns
- **Mainframe COBOL**: Analysis and modernization strategies
- **Cloud Migration**: Containerization and Kubernetes deployment patterns
- **API Integration**: GraphQL, gRPC, and event-driven architectures

## Workshop Structure

Each workshop follows a consistent structure:

1. **Learning Objectives**: Clear goals and expected outcomes
2. **Prerequisites**: Required tools, knowledge, and setup instructions
3. **Hands-On Exercises**: Step-by-step guided activities
4. **Real-World Scenarios**: Production-realistic examples
5. **Best Practices**: Industry-standard patterns and safety considerations
6. **Key Takeaways**: Summary of concepts and next steps

## Prerequisites

### General Requirements
- **IBM Bob**: Access to IBM Bob (IDE extension or CLI)
- **Git**: For cloning this repository
- **Code Editor**: VS Code recommended (with Bob extension)

### Workshop-Specific Requirements
Each workshop has specific tool requirements listed in its README. Common tools include:
- Python 3.8+
- Node.js 16+ (for React workshops)
- Docker (optional, for containerized scenarios)
- SQLite 3
- Bash 4+

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.ibm.com/ClientEngineering/bob.git
cd bob
```

### 2. Choose a Workshop
Navigate to the `LABs/` directory and select a workshop based on your:
- **Industry focus** (Automotive, Banking, General DevOps)
- **Technology stack** (C++, Python, React)
- **Skill level** (Beginner, Intermediate, Advanced)
- **Time available** (15 minutes to 2 hours)

### 3. Follow the Workshop Guide
Each workshop includes detailed step-by-step instructions with:
- Code examples
- Expected outputs
- Troubleshooting tips
- Discussion points for group sessions

## Target Audience

These workshops are designed for:

- **Software Engineers**: Developers working with legacy or complex codebases
- **Solution Architects**: Technical leaders evaluating AI-assisted development tools
- **DevOps Engineers**: Teams implementing automated recovery and CI/CD pipelines
- **Technical Managers**: Decision-makers exploring AI productivity tools
- **Client Engineering Teams**: IBM teams conducting client workshops and POCs

## Workshop Difficulty Levels

| Level | Description | Recommended For |
|-------|-------------|-----------------|
| **Beginner** | Basic concepts, guided exercises | New to Bob or the technology |
| **Intermediate** | Real-world scenarios, some autonomy | Familiar with the tech stack |
| **Advanced** | Complex systems, open-ended challenges | Experienced developers |

## Additional Resources

### IBM Bob Documentation
- **Internal Box Folder**: [IBM Bob Early Access Resources](https://ibm.box.com/s/cmlkdo7dlzqucsr05uwkz189kbdhz7h8)
- **Bob CLI Documentation**: Available through IBM internal channels
- **Bob IDE Extension**: Install from VS Code marketplace (IBM internal)

### Support & Feedback
For questions, issues, or feedback:
1. Open an issue in this repository
2. Contact the IBM Client Engineering EMEA team
3. Join the IBM Bob Early Access Program community

## Contributing

This repository is actively maintained by IBM Client Engineering EMEA. Contributions are welcome:

1. **New Workshops**: Propose new industry scenarios or technology stacks
2. **Improvements**: Enhance existing workshop content
3. **Bug Fixes**: Report or fix issues in workshop materials
4. **Translations**: Help make workshops available in multiple languages

## License

This repository is for **IBM internal use** and **IBM Early Access Bob Program** participants. All materials are confidential and should not be shared outside authorized channels.

## About IBM Client Engineering EMEA

IBM Client Engineering EMEA helps clients accelerate their digital transformation through hands-on technical engagements, proof-of-concepts, and innovative solution development. We combine deep technical expertise with IBM's cutting-edge technologies to deliver measurable business outcomes.

---

**Last Updated**: February 2026  
**Maintained By**: IBM Client Engineering EMEA  
**Repository**: https://github.ibm.com/ClientEngineering/bob

---

## Quick Navigation

- [AI-Assisted Pipeline Recovery →](LABs/AI-Assisted%20Pipeline%20Recovery/)
- [Automotive C++ Workshop →](LABs/Automotive%20%28C%2B%2B%29/)
- [Banking Industry Workshop →](LABs/Banking%20Industry%20%28Python%20and%20React%20with%20Carbon%29/)
- [IBM i Application Modernization →](LABs/IBM-i-Application-Modernization-with-Bob/)

**Ready to get started?** Choose a workshop above and dive in!
=======
IBM Client Engineering EMEA Bob Repository
