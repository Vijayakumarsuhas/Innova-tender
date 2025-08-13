# Innova-tender
mkdir innovatender
cd innovatender
mkdir templates static
Flask==2.3.2
Flask-WTF==1.1.1
WTForms==3.0.1

models.py

from datetime import datetime

TENDERS = []
BIDS = []
EVALUATIONS = []
AUDIT_LOGS = []

def add_tender(title, description, criteria):
    tender_id = len(TENDERS) + 1
    TENDERS.append({
        'id': tender_id,
        'title': title,
        'description': description,
        'criteria': criteria,
        'created_at': datetime.now()
    })
    return tender_id

def add_bid(tender_id, vendor, bid_amount, technical_score):
    bid_id = len(BIDS) + 1
    BIDS.append({
        'id': bid_id,
        'tender_id': tender_id,
        'vendor': vendor,
        'bid_amount': bid_amount,
        'technical_score': technical_score,
        'submitted_at': datetime.now()
    })
    return bid_id

def get_tenders():
    return TENDERS

def get_bids_for_tender(tender_id):
    return [b for b in BIDS if b['tender_id'] == tender_id]

def add_evaluation(bid_id, final_score):
    EVALUATIONS.append({
        'bid_id': bid_id,
        'final_score': final_score,
        'evaluated_at': datetime.now()
    })

def get_evaluations():
    return EVALUATIONS

def add_audit_log(action, data_hash):
    AUDIT_LOGS.append({
        'action': action,
        'hash': data_hash,
        'timestamp': datetime.now()
    })

def get_audit_logs():
    return AUDIT_LOGS
blockchain.py

import hashlib

BLOCKCHAIN = []

def hash_data(data):
    return hashlib.sha256(str(data).encode()).hexdigest()

def add_block(action, data):
    previous_hash = BLOCKCHAIN[-1]['hash'] if BLOCKCHAIN else '0'
    block_data = {
        'action': action,
        'data': data,
        'previous_hash': previous_hash,
    }
    block_hash = hash_data(str(block_data))
    block = {
        'index': len(BLOCKCHAIN) + 1,
        'action': action,
        'data': data,
        'hash': block_hash,
        'previous_hash': previous_hash,
    }
    BLOCKCHAIN.append(block)
    return block_hash

def get_chain():
    return BLOCKCHAIN
app.py

from flask import Flask, render_template, request, redirect, url_for
from models import *
from blockchain import add_block, get_chain

app = Flask(__name__)
app.secret_key = "innovatender"

@app.route('/')
def index():
    tenders = get_tenders()
    return render_template('index.html', tenders=tenders)

@app.route('/tender/create', methods=['GET', 'POST'])
def create_tender():
    if request.method == "POST":
        title = request.form['title']
        description = request.form['description']
        criteria = request.form['criteria']
        tender_id = add_tender(title, description, criteria)
        # Blockchain log
        hash_val = add_block('CREATE_TENDER', {'title': title})
        add_audit_log('CREATE_TENDER', hash_val)
        return redirect(url_for('index'))
    return render_template('create_tender.html')

@app.route('/tender/<int:tender_id>/submit_bid', methods=['GET', 'POST'])
def submit_bid(tender_id):
    if request.method == "POST":
        vendor = request.form['vendor']
        bid_amount = float(request.form['bid_amount'])
        # Simple AI: Higher score for lower bids (demo only)
        technical_score = max(0, 100 - int(bid_amount / 1000))
        bid_id = add_bid(tender_id, vendor, bid_amount, technical_score)
        hash_val = add_block('SUBMIT_BID', {'vendor': vendor})
        add_audit_log('SUBMIT_BID', hash_val)
        return redirect(url_for('index'))
    return render_template('submit_bid.html', tender_id=tender_id)

@app.route('/tender/<int:tender_id>/evaluate')
def evaluate(tender_id):
    bids = get_bids_for_tender(tender_id)
    for bid in bids:
        final_score = int((bid['technical_score'] * 0.6) + ((100-bid['bid_amount']/1000)*0.4))
        add_evaluation(bid['id'], final_score)
        hash_val = add_block('EVALUATE_BID', {'bid_id': bid['id'], 'score': final_score})
        add_audit_log('EVALUATE_BID', hash_val)
    evaluations = get_evaluations()
    # Sort by highest score for demo
    ranked_bids = sorted([(b['vendor'], e['final_score']) 
                          for b in bids 
                          for e in evaluations if e['bid_id'] == b['id']],
                         key=lambda x: x[1], reverse=True)
    return render_template('evaluate.html', bids=ranked_bids)

@app.route('/audit_log')
def audit_log():
    logs = get_audit_logs()
    chain = get_chain()
    return render_template('audit_log.html', logs=logs, chain=chain)

if __name__ == "__main__":
    app.run(debug=True)
Templates
Save these files inside the templates/ directory.

templates/index.html

<h2>InnovaTender - Demo</h2>
<a href="{{ url_for('create_tender') }}">Create Tender</a> |
<a href="{{ url_for('audit_log') }}">View Audit Log</a>
<ul>
{% for t in tenders %}
<li>
<b>{{ t.title }}</b>: {{ t.description }} <br>
Criteria: {{ t.criteria }} <br>
<a href="{{ url_for('submit_bid', tender_id=t.id) }}">Submit Bid</a> |
<a href="{{ url_for('evaluate', tender_id=t.id) }}">Evaluate Bids</a>
</li>
{% endfor %}
</ul>
templates/create_tender.html

<h3>Create Tender</h3>
<form method="post">
Title: <input name="title"><br>
Description: <input name="description"><br>
Criteria: <input name="criteria"><br>
<input type="submit" value="Create">
</form>
templates/submit_bid.html

<h3>Submit Bid for Tender #{{ tender_id }}</h3>
<form method="post">
Vendor Name: <input name="vendor"><br>
Bid Amount: <input name="bid_amount" type="number"><br>
<input type="submit" value="Submit Bid">
</form>
templates/evaluate.html

<h3>Bid Evaluation Results</h3>
<table border="1">
<tr><th>Vendor</th><th>Final Score</th></tr>
{% for vendor, score in bids %}
<tr><td>{{ vendor }}</td><td>{{ score }}</td></tr>
{% endfor %}
</table>
<a href="/">Back to Home</a>
templates/audit_log.html

<h3>Audit Log (Blockchain)</h3>
<table border="1">
<tr><th>Action</th><th>Hash</th><th>Timestamp</th></tr>
{% for log in logs %}
<tr>
<td>{{ log.action }}</td>
<td>{{ log.hash[:8] }}...</td>
<td>{{ log.timestamp }}</td>
</tr>
{% endfor %}
</table>

<h4>Blockchain Ledger:</h4>
<ol>
{% for block in chain %}
<li>{{ block.index }} | {{ block.action }} | Hash: {{ block.hash[:8] }}... | Prev: {{ block.previous_hash[:8] }}...</li>
{% endfor %}
</ol>

<a href="/">Back to Home</a>
(Optional) Add a simple CSS file in static/style.css.
3. Zip the Folder
After saving all files as above:

On Windows: Right-click the innovatender folder > "Send to" > "Compressed (zipped) folder"
On Mac/Linux:
cd ..
zip -r innovatender.zip innovatender/
4. Run Your Demo
Install dependencies:
pip install -r requirements.txt
Start the app:
python app.py
Open http://localhost:5000 in your browser.
If you’d like a GitHub repository

yes for github repository


Absolutely! Here’s how you can set up your Innovatender Flask prototype as a GitHub repository, step by step.

1. Initialize Your Local Git Repository
Navigate to your project directory:

cd path/to/innovatender
git init
