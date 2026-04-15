import streamlit as st
from datetime import datetime, timedelta

st.set_page_config(page_title="Trabalho AV1 - APS", layout="wide")
st.sidebar.title("Navegação de Exercícios")
opcao = st.sidebar.selectbox("Escolha a questão:", ["Q04 - Remédios", "Q06 - Comanda", "Q11 - Herança"])

# --- QUESTÃO 04: HORÁRIO DE REMÉDIOS ---
if opcao == "Q04 - Remédios":
    st.header("💊 Controle de Horário de Remédios")
    with st.form("remedio_form"):
        nome_r = st.text_input("Nome do Remédio")
        qtd_vezes = st.number_input("Vezes ao dia", min_value=1, value=3)
        data_ini = st.time_input("Horário da primeira dose", datetime.now())
        submit = st.form_submit_button("Gerar Planilha")

    if submit:
        st.subheader("Planilha de Horários Sugerida")
        intervalo = 24 // qtd_vezes
        for i in range(qtd_vezes):
            horario = (datetime.combine(datetime.today(), data_ini) + timedelta(hours=i*intervalo)).time()
            st.write(f"Dose {i+1}: **{horario.strftime('%H:%M')}**")

# --- QUESTÃO 06: COMANDA ELETRÔNICA ---
elif opcao == "Q06 - Comanda":
    st.header("🍞 Comanda Eletrônica - Padaria Doce Sabor")
    num_comanda = st.number_input("Nº da Comanda", step=1)
    
    if "itens" not in st.session_state:
        st.session_state.itens = []

    col1, col2 = st.columns(2)
    with col1:
        prod = st.text_input("Produto")
    with col2:
        preco = st.number_input("Preço Unitário", min_value=0.0)
    
    if st.button("Adicionar à Comanda"):
        st.session_state.itens.append({"Produto": prod, "Preço": preco})

    if st.session_state.itens:
        df_comanda = st.session_state.itens
        st.table(df_comanda)
        total = sum(item["Preço"] for item in df_comanda)
        st.success(f"**Total da Comanda {num_comanda}: R$ {total:.2f}**")

# --- QUESTÃO 11: HERANÇA ---
elif opcao == "Q11 - Herança":
    st.header("👥 Sistema de Cadastro (Herança)")
    tipo = st.radio("Tipo de Cadastro", ["Funcionário", "Cliente"])
    
    st.text_input("Nome (Atributo de Pessoa)")
    st.date_input("Data de Nascimento (Atributo de Pessoa)")
    
    if tipo == "Funcionário":
        st.number_input("Matrícula", step=1)
        st.number_input("Salário", min_value=0.0)
    else:
        st.text_input("Código do Cliente")
        st.text_input("Profissão")
    
    st.button(f"Cadastrar {tipo}")
