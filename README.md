<div align="center">

# Viktor Rocha

### Engenheiro de Dados · 20+ anos em tecnologia, construindo sistemas em produção
### Data Engineer · 20+ years in technology, building production systems

📍 Manaus, Brasil · Aberto a vagas remotas de Engenharia de Dados

<a href="mailto:viktoorrocha@gmail.com"><img src="https://img.shields.io/badge/Email-viktoorrocha%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.linkedin.com/in/viktor-rocha/"><img src="https://img.shields.io/badge/LinkedIn-Viktor_Rocha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://sinan-vigilancia-am.streamlit.app/"><img src="https://img.shields.io/badge/Painel_ao_vivo-Dengue_no_AM-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Painel ao vivo"></a>

</div>

---

## O que eu faço / What I do

Construo pipelines de dados ponta a ponta com dados públicos reais de saúde, do extrato bruto até o indicador pronto para decisão. Meu foco é **qualidade e confiabilidade**: arquitetura medalhão, testes automatizados, reconciliação entre camadas e decisões documentadas — não só o código rodando.

I build end-to-end data pipelines on real public health data, from raw extract to decision-ready indicators. My focus is **quality and reliability**: medallion architecture, automated tests, reconciliation between layers, and documented decisions — not just working code.

---

<h2 align="center">📊 Projetos em destaque / Featured projects</h2>

### 🦟 [Vigilância da dengue no Amazonas](https://github.com/Viktoorrocha/sinan-vigilancia-am)

Pipeline com dados públicos do SINAN (DataSUS), 2022 a 2025, transformando notificações em indicadores semanais por município.

- **25.071 notificações** processadas, em **54 dos 62 municípios** do Amazonas, com **30 óbitos**
- Arquitetura medalhão com dbt no Databricks, **18 testes de qualidade a cada execução**, reconciliação silver ↔ gold sem perda de registros
- DAG do Airflow com 4 tarefas, ciclo completo em **cerca de 3 minutos**
- [Painel público ao vivo](https://sinan-vigilancia-am.streamlit.app/)

<p align="center">
    <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Apache Airflow">
    <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt">
    <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks">
    <img src="https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat-square" alt="Delta Lake">
    <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

### 🏥 [Internações oncológicas no Amazonas](https://github.com/Viktoorrocha/sis-sus-oncologia-am)

Pipeline com dados públicos do SIH-SUS, 2019 a 2023, sobre internações por câncer (CID C00–C97).

- **21.076 internações** e **2.730 óbitos** (~13%), com modelo dimensional: fato de internações + dimensão de estabelecimentos do CNES (**3.034 estabelecimentos**)
- **91,7% de completude** (55 de 60 meses): os 5 meses sem dado na fonte não foram preenchidos com zero — decisão documentada em `NOTAS_DADOS.md`
- Orquestração com Databricks Workflows e dashboard em Lakeview

<p align="center">
    <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks">
    <img src="https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat-square" alt="Delta Lake">
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL">
</p>

---

<h2 align="center">🧰 Stack principal / Core stack</h2>

<div align="center">

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL">
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks">
  <img src="https://img.shields.io/badge/Delta_Lake-00ADD4?style=for-the-badge" alt="Delta Lake">
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/Parquet-50ABF1?style=for-the-badge&logo=apacheparquet&logoColor=white" alt="Parquet">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

<p align="center"><i>Base de 20+ anos em backend: Django, Flask, REST APIs, Redis, Celery, Linux e Bash.</i></p>

</div>

---

<h2 align="center">💼 Trajetória / Background</h2>

<p align="center">20+ anos em desenvolvimento backend, arquitetura de sistemas, liderança técnica e Product Management, incluindo quatro anos em um hospital oncológico, o que trouxe contexto real sobre dados de saúde, o domínio dos meus projetos.</p>

<p align="center">20+ years in backend development, systems architecture, technical leadership and Product Management, including four years at an oncology hospital, which gave me real context on healthcare data, the domain of my projects.</p>

<p align="center">Setores: saúde (DataSUS), agronegócio e crédito rural.</p>
