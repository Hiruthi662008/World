# World
First repository on GitHub by me 
Title: Virtual Lab for Somatic Hybridization

Description:
This virtual lab simulates the process of somatic hybridization in plant cells. 
Users can explore steps like protoplast isolation, fusion using PEG, selection of hybrid cells, and regeneration into hybrid plants.

Features:
- Step-by-step simulation of somatic hybridization
- Interactive visuals and explanations
- Quiz to test understanding
- Educational content for biotechnology students

Objective:
To help students understand somatic hybridization without needing a physical lab setup.

Technologies Used:
- Python
- Streamlit
- GitHub (for hosting)

Outcome:
Students will learn how hybrid plants are produced by fusing somatic cells from different species. 

import streamlit as st

st.set_page_config(page_title="Somatic Hybridization Virtual Lab", layout="wide")

st.title("🧪 Virtual Lab: Somatic Hybridization")

menu = st.sidebar.selectbox("Choose Section", [
    "Introduction",
    "Step 1: Protoplast Isolation",
    "Step 2: Fusion",
    "Step 3: Selection",
    "Step 4: Regeneration",
    "Quiz"
])

# -------------------------------
# INTRODUCTION
# -------------------------------
if menu == "Introduction":
    st.header("What is Somatic Hybridization?")
    st.write("""
    Somatic hybridization is a technique where two plant cells are fused 
    to form a hybrid cell, which can develop into a hybrid plant.
    
    It is used in:
    - Crop improvement
    - Disease resistance
    - Genetic diversity
    """)

# -------------------------------
# STEP 1
# -------------------------------
elif menu == "Step 1: Protoplast Isolation":
    st.header("Step 1: Protoplast Isolation")
    st.write("""
    Plant cells are treated with enzymes like cellulase and pectinase 
    to remove the cell wall and obtain protoplasts.
    """)

    st.image("https://upload.wikimedia.org/wikipedia/commons/3/3c/Plant_protoplast.png", caption="Protoplast")

# -------------------------------
# STEP 2
# -------------------------------
elif menu == "Step 2: Fusion":
    st.header("Step 2: Fusion")
    st.write("""
    Protoplasts from two different plants are fused using:
    - PEG (Polyethylene Glycol)
    - Electric shock (Electrofusion)
    """)

    if st.button("Simulate Fusion"):
        st.success("Fusion Successful! Hybrid cell formed 🧬")

# -------------------------------
# STEP 3
# -------------------------------
elif menu == "Step 3: Selection":
    st.header("Step 3: Selection")
    st.write("""
    Hybrid cells are selected using selective media.
    Only successfully fused cells survive.
    """)

# -------------------------------
# STEP 4
# -------------------------------
elif menu == "Step 4: Regeneration":
    st.header("Step 4: Regeneration")
    st.write("""
    The hybrid cells are cultured to regenerate into a full plant.
    This is done using plant tissue culture techniques.
    """)

# -------------------------------
# QUIZ
# -------------------------------
elif menu == "Quiz":
    st.header("📝 Quiz")

    q1 = st.radio("1. What is removed to form protoplast?", 
                  ["Cell wall", "Nucleus", "Mitochondria"])

    q2 = st.radio("2. Which chemical is used for fusion?", 
                  ["PEG", "NaCl", "HCl"])

    if st.button("Submit"):
        score = 0

        if q1 == "Cell wall":
            score += 1
        if q2 == "PEG":
            score += 1

        st.success(f"Your Score: {score}/2 🎯") 
streamlit

pip install streamlit
streamlit run app.py
