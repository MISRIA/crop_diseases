# AI Powered Crop Disease Detection System

A web-based application that uses artificial intelligence to identify crop diseases from leaf images. This system helps farmers quickly diagnose plant diseases and provides treatment and prevention recommendations.

## Features

- 🌱 **Easy Image Upload**: Drag and drop or browse to upload leaf images
- 🤖 **AI-Powered Detection**: Advanced machine learning model for disease identification
- 📊 **Detailed Results**: Disease name, symptoms, treatment, and prevention suggestions
- 💊 **Treatment Recommendations**: Actionable treatment steps for identified diseases
- 🛡️ **Prevention Tips**: Preventive measures to avoid future infections
- 📱 **Responsive Design**: Works on desktop, tablet, and mobile devices

## Supported Crops

The system can detect diseases in:
- **Apple**: Apple Scab, Black Rot, Cedar Apple Rust
- **Corn (Maize)**: Cercospora Leaf Spot, Common Rust, Northern Leaf Blight
- **Grape**: Black Rot, Esca, Leaf Blight
- **Potato**: Early Blight, Late Blight
- **Tomato**: Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl Virus

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Setup Steps

1. **Clone or download this repository**

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the web interface**
   - Open your browser and navigate to: `http://localhost:5000`

## Usage

1. **Upload an Image**:
   - Click "Choose Image" or drag and drop a leaf image onto the upload area
   - Supported formats: PNG, JPG, JPEG, GIF

2. **Analyze**:
   - Click the "Analyze Disease" button
   - Wait for the AI to process the image

3. **Review Results**:
   - View the detected disease name and confidence level
   - Read symptoms, treatment recommendations, and prevention measures
   - Take appropriate action based on the suggestions

## Project Structure

```
Disease Detection/
│
├── app.py                 # Flask backend application
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
│
├── templates/
│   └── index.html        # Frontend HTML template
│
├── static/
│   └── css/
│       └── style.css     # Styling for the web interface
│
├── uploads/              # Temporary storage for uploaded images
└── models/               # Directory for AI model files
```

## Model Training

**Note**: The current implementation includes a basic model structure. For production use, you should:

1. **Train a custom model** using a dataset like:
   - Plant Village Dataset
   - Custom agricultural disease datasets

2. **Replace the placeholder model** in `app.py` with your trained model

3. **Save your trained model** as `models/crop_disease_model.h5`

The system will automatically use a trained model if one is found in the `models/` directory.

## Technologies Used

- **Backend**: Flask (Python web framework)
- **Frontend**: HTML5, CSS3, JavaScript
- **AI/ML**: TensorFlow, Keras
- **Image Processing**: Pillow (PIL)
- **Data Processing**: NumPy

## Limitations

- The current model is a demonstration placeholder. For accurate predictions, train the model with real disease datasets.
- Image quality affects detection accuracy - use clear, well-lit images of leaves.
- Some diseases may have similar visual symptoms, which can affect detection.

## Future Improvements

- [ ] Train model on real agricultural datasets
- [ ] Add more crop types and diseases
- [ ] Implement user accounts and history tracking
- [ ] Add multilingual support
- [ ] Create mobile app version
- [ ] Integration with agricultural databases
- [ ] Real-time camera capture feature

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is open source and available for educational and agricultural use.

## Support

For issues, questions, or contributions, please open an issue on the repository.

---

**Disclaimer**: This tool is designed to assist farmers but should be used alongside expert agricultural consultation. Always verify results with agricultural professionals before applying treatments.

