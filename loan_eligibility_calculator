import streamlit as st

st.set_page_config(page_title="💳 Loan Eligibility Checker", page_icon="💰", layout="centered")

# ---------- STYLING ----------
st.markdown("""
    <style>
    .main {
        background-color: #e6f0ff;
    }
    div.block-container {
        padding-top: 2rem;
        padding-bottom: 2rem;
    }
    .stButton>button {
        color: white;
        background-color: #4CAF50;
        border-radius: 8px;
        height: 3em;
        width: 100%;
    }
    </style>
""", unsafe_allow_html=True)

# ---------- TITLE ----------
st.markdown("## 💰 Smart Loan Eligibility Calculator")
st.markdown("##### Estimate your loan eligibility based on your income, expenses, EMIs, credit score, age, and employment type.")

st.divider()

# ---------- INPUT SECTION ----------
col1, col2 = st.columns(2)

with col1:
    age = st.slider("🎂 Age", min_value=18, max_value=70, value=30)
    income = st.number_input("💵 Monthly Income (₹)", min_value=1000, step=500)

with col2:
    employment_type = st.selectbox("👔 Employment Status", ["Salaried", "Self-Employed", "Unemployed"])
    expenses = st.number_input("💸 Monthly Expenses (₹)", min_value=0, step=500)

existing_emi = st.number_input("🏦 Existing Loan EMIs (₹)", min_value=0, step=500)
credit_score = st.slider("📊 Credit Score", min_value=300, max_value=900, value=750)
interest_rate = st.slider("📈 Interest Rate (Annual %)", min_value=6.0, max_value=24.0, value=12.0, step=0.5)
tenure_years = st.slider("⏳ Loan Tenure (Years)", min_value=1, max_value=10, value=5)

st.divider()

# ---------- FOIR CALCULATION ----------
def get_foir_limit(score, employment):
    if employment == "Unemployed":
        return 0.0
    if score >= 750:
        return 0.6 if employment == "Salaried" else 0.5
    elif score >= 700:
        return 0.5 if employment == "Salaried" else 0.45
    elif score >= 650:
        return 0.4 if employment == "Salaried" else 0.35
    else:
        return 0.35 if employment == "Salaried" else 0.3

# ---------- EMI FORMULA ----------
def calculate_emi(principal, annual_rate, years):
    monthly_rate = annual_rate / (12 * 100)
    n = years * 12
    if monthly_rate == 0:
        return principal / n
    emi = principal * monthly_rate * ((1 + monthly_rate) ** n) / (((1 + monthly_rate) ** n) - 1)
    return emi

# ---------- LOAN ELIGIBILITY ----------
def calculate_loan_eligibility(income, expenses, existing_emi, credit_score, interest_rate, tenure, employment_type):
    foir = get_foir_limit(credit_score, employment_type)
    if foir == 0.0:
        return 0, "Unemployed applicants are generally not eligible for personal loans."

    max_emi_capacity = (income - expenses) * foir
    net_emi_capacity = max_emi_capacity - existing_emi

    if net_emi_capacity <= 0:
        return 0, "Your current EMIs and expenses exceed your eligible FOIR limit."

    per_lakh_emi = calculate_emi(100000, interest_rate, tenure)
    eligible_loan = (net_emi_capacity / per_lakh_emi) * 100000
    return eligible_loan, None

# ---------- BUTTON ----------
if st.button("📊 Calculate Loan Eligibility"):
    loan_amount, warning = calculate_loan_eligibility(
        income, expenses, existing_emi, credit_score, interest_rate, tenure_years, employment_type
    )

    if warning:
        st.error(f"⚠️ {warning}")
    elif loan_amount <= 0:
        st.warning("❌ Based on your inputs, you are not eligible for a loan at this time.")
    else:
        st.success(f"🎉 You are eligible for a loan up to: ₹{loan_amount:,.0f}")
        st.markdown(f"""
        - **Net EMI Capacity (after obligations)**: ₹{(income - expenses) * get_foir_limit(credit_score, employment_type) - existing_emi:,.0f}
        - **FOIR Limit Used**: {get_foir_limit(credit_score, employment_type)*100:.0f}%
        - **Existing EMIs:** ₹{existing_emi:,.0f}
        - **EMI per ₹1 Lakh:** ₹{calculate_emi(100000, interest_rate, tenure_years):,.0f}
        - **Employment Type**: {employment_type}
        - **Credit Score**: {credit_score}
        - **Age**: {age}
        """)
