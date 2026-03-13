# MediAI - Melanoma Detection System
## Complete Implementation Guide

---

## 📋 Project Overview

**MediAI** is an AI-assisted melanoma detection system designed for medical professionals. It combines:
- **Frontend**: Responsive web interface for image upload and analysis
- **Backend**: Flask API serving the trained DenseNet121 deep learning model
- **Model**: DenseNet121 neural network trained on 10,000 melanoma images

### Model Performance
- **Accuracy**: 92.10%
- **Precision**: 96.47%
- **Recall**: 87.40%
- **AUC-ROC**: 97.76%
- **AUC-PR**: 98.21%

---

## 🚀 Quick Start (5 Minutes)

### 1. **Prepare Your Model**

From your Google Colab notebook, export the model:

```python
# In your Colab notebook, after training:
model.save("model.h5")

# Or for newer TensorFlow versions:
model.save("model.keras")

# Download the file to your local machine
```

Place the model file (`model.h5` or `model.keras`) in the `e:\FFFFF` directory.

### 2. **Install Python Dependencies**

```bash
cd e:\FFFFF
pip install -r requirements.txt
```

### 3. **Start the Flask Backend**

```bash
python flask_app.py
```

Expected output:
```
============================================================
Melanoma Detection API
============================================================
API running on http://localhost:5000
Health check: http://localhost:5000/health
Model Info: http://localhost:5000/model-info
============================================================
```

### 4. **Open the Website**

Open `index.html` in your web browser or use a local server:

```bash
# Python 3
python -m http.server 8000

# Then visit: http://localhost:8000
```

---

## 📁 Project Structure

```
e:\FFFFF\
├── index.html              # Main web interface
├── script.js              # Frontend JavaScript logic
├── styles.css             # UI styling
├── flask_app.py           # Backend API server
├── model.h5               # (Download from Colab) Trained model
├── requirements.txt       # Python dependencies
└── uploads/               # (Auto-created) Temporary image storage
```

---

## 🔧 Installation Guide

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Modern web browser (Chrome, Firefox, Edge, Safari)
- Your trained model file (model.h5 or model.keras)

### Step-by-Step Installation

#### 1. **Download Model from Colab**

```python
# In Google Colab:
from google.colab import files

# If using Google Drive (recommended):
from google.colab import drive
drive.mount('/content/drive')

# Copy model:
!cp best_model.keras /content/drive/MyDrive/model.keras
# Or download directly:
files.download('best_model.keras')
```

#### 2. **Set Up Python Environment**

```bash
# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate

# Install requirements
pip install -r requirements.txt
```

#### 3. **Configure Backend**

Edit `flask_app.py` line 4 to set the model path:

```python
# Change this:
# if os.path.exists('model.keras'):
# To this if your model file is named differently:
MODEL_PATH = 'your_model_path.h5'
```

#### 4. **Test Backend**

```bash
python flask_app.py
```

Then open in browser: `http://localhost:5000/health`

---

## 🌐 Architecture

### Frontend Flow
```
User Uploads Image
    ↓
JavaScript processes image
    ↓
FormData sent to Flask API
    ↓
Results received
    ↓
Display predictions & visualization
```

### Backend Flow
```
Receive image file
    ↓
Preprocess (224×224, normalize)
    ↓
Load DenseNet121 model
    ↓
Make prediction
    ↓
Return JSON with results
```

---

## 📊 Using the System

### 1. **Login**
- Email: Use any email (demo mode)
- Password: Use any password (demo mode)
- Check "Remember me" to stay logged in

### 2. **Upload Image**
- Click upload area or drag & drop
- Supported formats: JPG, PNG, GIF, BMP
- Maximum size: 10 MB

### 3. **Enter Patient Information** (Optional)
- Patient ID: Required
- Age: Optional
- Clinical Notes: Optional

### 4. **Click "Analyze Image"**
- Model processes image (2-5 seconds)
- Displays prediction and confidence scores
- Shows clinical recommendations

### 5. **Review Results**
- **Green (Benign)**: Low cancer risk
- **Red (Malignant)**: High cancer risk
- Confidence percentage shows model certainty

### 6. **Save/Print Report**
- Print button: Print to paper or PDF
- Download button: Save as text file
- History tab: View past analyses

---

## 🔌 API Endpoints

### 1. **Health Check**
```
GET http://localhost:5000/health
```
Response:
```json
{
  "status": "healthy",
  "model_loaded": true,
  "message": "Melanoma Detection API is running"
}
```

### 2. **Model Information**
```
GET http://localhost:5000/model-info
```
Response:
```json
{
  "model_name": "DenseNet121 Melanoma Detector",
  "accuracy": 0.9210,
  "precision": 0.9647,
  ...
}
```

### 3. **Predict**
```
POST http://localhost:5000/predict
Content-Type: multipart/form-data

Form Parameters:
- image: [image file] (required)
- patient_id: string (optional)
- age: integer (optional)
- doctor_email: string (optional)
```

Response:
```json
{
  "prediction": "Benign",
  "malignant_probability": 0.23,
  "benign_probability": 0.77,
  "confidence": 0.77,
  "patient_id": "P-001",
  "age": 45
}
```

---

## ⚙️ Configuration

### Backend Configuration (`flask_app.py`)

```python
# Maximum file size: 10 MB
app.config['MAX_CONTENT_LENGTH'] = 10 * 1024 * 1024

# Allowed file extensions
ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif', 'bmp'}

# Upload folder
UPLOAD_FOLDER = 'uploads'

# API port (default 5000)
app.run(host='0.0.0.0', port=5000)
```

### Frontend Configuration (`script.js`)

```javascript
// Change backend URL if needed
const API_BASE_URL = 'http://localhost:5000';
```

---

## 🐛 Troubleshooting

### Problem: "ModuleNotFoundError: No module named 'tensorflow'"
**Solution:**
```bash
pip install tensorflow
# Or specific version:
pip install tensorflow==2.15.0
```

### Problem: "Model file not found"
**Solution:**
1. Download model from Colab
2. Place in `e:\FFFFF` directory
3. Ensure filename is `model.h5` or `model.keras`
4. Restart Flask app

### Problem: "CORS error" or "Cannot fetch from API"
**Solution:**
1. Ensure Flask backend is running on port 5000
2. Check if `flask-cors` is installed
3. Verify `API_BASE_URL` in script.js matches backend URL

### Problem: "Image not processing correctly"
**Solution:**
1. Check image format (JPG/PNG preferred)
2. Image should be at least 224×224 pixels
3. Maximum 10 MB file size

### Problem: Predictions seem random/incorrect
**Solution:**
1. Verify model file is correct (DenseNet121)
2. Model should be trained on melanoma dataset
3. Check preprocessing in `flask_app.py` (224×224, 0-1 normalization)

---

## 📱 Image Requirements

For best predictions, images should have:
- ✓ Clear focus on skin lesion
- ✓ Good lighting (natural light preferred)
- ✓ Minimum resolution: 640×480
- ✓ Lesion filling 30-70% of image
- ✓ No filters or heavy compression
- ✗ Avoid: Blurry images, poor lighting, extreme zoom

---

## 🔒 Security & Privacy

### For Production Deployment

1. **Use HTTPS/SSL**
   - Install SSL certificate
   - Redirect HTTP to HTTPS

2. **Database for Patient Records**
   - Implement proper database (PostgreSQL, MongoDB)
   - Encrypt patient data
   - Enable access control

3. **Authentication**
   - Implement proper login system
   - Use JWT or OAuth2
   - Rate limiting on API

4. **Compliance**
   - HIPAA compliance (if US-based)
   - GDPR compliance (if EU)
   - Regular security audits
   - Data encryption at rest and in transit

### Current Demo Mode
- ⚠️ No actual authentication
- ⚠️ Predictions use demo model or random scores
- ⚠️ Not suitable for production clinical use
- ⚠️ Patient data stored in browser localStorage only

---

## 🚢 Deployment Options

### Option 1: Local Network (Recommended for Testing)
```bash
python flask_app.py  # Backend
python -m http.server  # Frontend
```

### Option 2: Heroku (Free Tier)
```bash
# Install Heroku CLI
# Create Procfile:
web: python flask_app.py

# Deploy:
heroku create app-name
git push heroku main
```

### Option 3: Docker
```dockerfile
FROM python:3.11
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "flask_app.py"]
```

```bash
docker build -t melanoma-api .
docker run -p 5000:5000 melanoma-api
```

### Option 4: Cloud Platforms
- **AWS**: EC2 + API Gateway
- **Google Cloud**: Cloud Run + Cloud Storage
- **Azure**: App Service + Blob Storage
- **DigitalOcean**: Droplets + App Platform

---

## 📚 Model Improvement

To improve model accuracy:

1. **More Training Data**
   - Collect more diverse skin lesion images
   - Include various skin tones
   - Include different lighting conditions

2. **Data Augmentation**
   - Rotation, zoom, brightness adjustments
   - Currently implemented in Colab notebook

3. **Ensemble Methods**
   - Combine multiple models
   - Weighted averaging of predictions

4. **Transfer Learning**
   - Fine-tune on specific hospital data
   - Domain adaptation techniques

---

## 📖 Medical Use Guidelines

⚠️ **IMPORTANT DISCLAIMERS**

1. **NOT a Replacement for Professional Diagnosis**
   - AI is an assistive tool only
   - Professional medical judgment is required
   - Use alongside clinical examination

2. **Limitations**
   - Model trained on specific dataset
   - May not perform well on new/rare conditions
   - Image quality affects accuracy

3. **Clinical Recommendations**
   - High-risk predictions: Urgent specialist consultation
   - Borderline predictions: Close monitoring
   - Always perform biopsy for definitive diagnosis

4. **Documentation**
   - Document AI analysis in medical records
   - Include clinician's judgment
   - Maintain audit trail of analyses

---

## 📞 Support & Contact

For issues or questions:
1. Check Troubleshooting section
2. Review error logs in console
3. Verify all dependencies installed
4. Check file paths and configurations

---

## 📄 License & Attribution

- Model: DenseNet121
- Dataset: Melanoma Skin Cancer Dataset (Kaggle)
- Framework: TensorFlow/Keras
- License: Check original sources for licensing

---

## ✅ Checklist for Deployment

- [ ] Model file downloaded from Colab
- [ ] Python 3.8+ installed
- [ ] Virtual environment created
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Flask backend starts without errors
- [ ] Frontend loads in browser
- [ ] Image upload works
- [ ] Predictions display correctly
- [ ] Print/download reports work
- [ ] History saves in browser
- [ ] All disclaimers visible to users

---

## 📝 Version History

- **v1.0** (Initial Release)
  - DenseNet121 melanoma detector
  - Web interface with login
  - Report generation
  - Analysis history
  - Medical disclaimers

---

Last Updated: February 2024
**Status: Ready for Development/Testing**
