#!/usr/bin/env bash
# GitHub cleanup for kavi-svg
# Default = DRY RUN (sirf commands print hongi, kuch change nahi hoga).
# Asli changes ke liye:  APPLY=1 bash github_cleanup.sh
#
# Pehle ek baar setup:
#   1) GitHub CLI install karo: https://cli.github.com
#   2) gh auth login
#   3) gh auth refresh -s user      (bio update ke liye)

U="kavi-svg"

run() {
  if [ "${APPLY:-0}" = "1" ]; then
    echo ">> $*"; "$@" || echo "   (skipped/failed, aage badhte hain)"
  else
    echo "[dry-run] $*"
  fi
}

echo "=== 1. Profile bio ==="
run gh api -X PATCH user -f bio="AI/ML Engineer | Data Analyst Intern | Streamlit • RAG • CNN"

echo "=== 2. Descriptions + topics (archive se PEHLE, kyunki archived repo edit nahi hota) ==="
run gh repo edit "$U/SkyCity-ProfitSim" --add-topic machine-learning,xgboost,streamlit,data-science,monte-carlo
run gh repo edit "$U/agentrag-insight" --add-topic rag,django,llm,nlp,document-qa
run gh repo edit "$U/ptick" --add-topic typescript,dashboard,education,learning-platform
run gh repo edit "$U/pr_review" --description "Scores GitHub pull requests by risk using ML | Python" --add-topic github,pull-requests,machine-learning,code-review
run gh repo edit "$U/FlowerRecognitionCNN" --add-topic cnn,deep-learning,image-classification,tensorflow
run gh repo edit "$U/ML-Internship_Module" --description "Weekly ML fellowship modules: data cleaning, EDA, modeling (Python/R)" --add-topic machine-learning,data-analysis,eda
run gh repo edit "$U/C-Users-hp-Downloads-ML___Credit_Card_Fraud_Detection-.ipynb" --description "Credit card fraud detection with ML on imbalanced data" --add-topic fraud-detection,scikit-learn,machine-learning
run gh repo edit "$U/portfolio_Kavyanjali_AI" --add-topic portfolio,website

echo "=== 3. Rename (ugly names -> clean names) ==="
run gh repo rename pr-risk-analyzer --repo "$U/pr_review" --yes
run gh repo rename credit-card-fraud-detection --repo "$U/C-Users-hp-Downloads-ML___Credit_Card_Fraud_Detection-.ipynb" --yes

echo "=== 4. Archive CLEAR duplicates (reversible: Settings > Unarchive) ==="
for r in \
  portfolio_Kavyanjali \
  Kavyanjali-Bouddha \
  FlowerRecognitionCNN- \
  diabetes-disease-prediction-ml- \
  diabatese
do
  run gh repo archive "$U/$r" --yes
done

# --- Neeche wale tum khud decide karo, isliye comment mein hain. # hata ke use karo. ---
# HRMS ke 2 repos: jisme asli code hai wo rakho, dusra archive:
#   run gh repo archive "$U/HRMS-PAYROLL-" --yes
#   run gh repo archive "$U/HRMS-PAYROLL-_-Artifact-" --yes
# Chatbot ke 3 repos: sabse complete wala rakho, baaki archive:
#   run gh repo archive "$U/chatbot" --yes
#   run gh repo archive "$U/super-sniffle" --yes
# Tutorial se copy kiye hue (agar khud ka major kaam nahi hai):
#   run gh repo archive "$U/Heart-Disease-Prediction-END-2-END-" --yes
#   run gh repo archive "$U/SMS-Spam-Detection-using-TensorFlow-in-Python" --yes
# Template / khaali repos:
#   run gh repo archive "$U/Nassau_Project" --yes
#   run gh repo archive "$U/tanstack-template-b9ed6" --yes
#   run gh repo archive "$U/nn" --yes     # ya GitHub pe Settings se delete karo

echo
echo "Done. Ab manually 2 kaam: (a) profile pe 'Customize your pins' se pins set karo,"
echo "(b) naya README.md kavi-svg/kavi-svg repo mein paste karo."

