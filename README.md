# Invoice-Recognition

A Streamlit-based web application that leverages Google's Gemini AI to extract and analyze invoice information from images. Simply upload an invoice image and ask questions about it using natural language.

## Features

- 📷 **Image Upload**: Upload invoice images in JPG, JPEG, or PNG format
- 🤖 **AI-Powered Analysis**: Uses Google Gemini 2.5 Flash model for intelligent invoice parsing
- 💬 **Natural Language Queries**: Ask questions about invoice details in plain English
- 🎨 **User-Friendly Interface**: Built with Streamlit for an intuitive, interactive experience
- ⚡ **Fast Processing**: Optimized with the efficient Gemini 2.5 Flash model

## Technologies Used

- **Streamlit**: Web application framework
- **Google Generative AI**: Gemini 2.5 Flash model for image analysis
- **Python 3.7+**: Programming language
- **PIL/Pillow**: Image handling
- **python-dotenv**: Environment variable management

## Prerequisites

Before you begin, ensure you have the following:

- Python 3.7 or higher installed on your system
- A Google Cloud account with Generative AI API enabled
- A Google API key for Gemini access

## Installation

1. **Clone or download the repository**
   ```bash
   cd Invoice-Recognition
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Setup

1. **Get your Google API Key**
   - Visit [Google AI Studio](https://aistudio.google.com/apikey)
   - Create a new API key if you don't have one
   - Copy your API key

2. **Create a `.env` file**
   - In the project root directory, create a file named `.env`
   - Add your API key:
     ```
     GOOGLE_API_KEY=your_api_key_here
     ```
   - **Important**: Keep this file private and never commit it to version control

3. **Verify setup**
   - Ensure `requirements.txt` contains all needed packages
   - Check that `.env` file is in your `.gitignore` (if using Git)

## Usage

1. **Run the application**
   ```bash
   streamlit run app.py
   ```

2. **Access the web interface**
   - The app will automatically open in your default browser
   - Usually accessible at `http://localhost:8501`

3. **Extract invoice information**
   - Enter your query in the "Input Prompt" field (e.g., "What is the total amount?", "Who is the vendor?", "What is the invoice date?")
   - Click "Upload an image" and select an invoice image
   - Review your uploaded image in the preview
   - Click "Tell me the invoice details" to get the AI analysis
   - View the response from Gemini below the interface

## Example Queries

- "What is the total invoice amount?"
- "Who is the vendor/supplier?"
- "What is the invoice date and due date?"
- "List all line items with quantities and prices"
- "What is the invoice number?"
- "Extract the payment terms and conditions"
- "What is the billing address?"

## How It Works

1. User uploads an invoice image (JPG, JPEG, or PNG)
2. The image is encoded into bytes along with its MIME type
3. The Gemini 2.5 Flash model analyzes the image based on the user's query
4. The extracted information is returned and displayed in the app

## Notes

- **Free Tier**: Uses Gemini 2.5 Flash model to ensure compatibility with Google's free tier
- **Image Quality**: Higher quality images produce better results
- **Privacy**: Invoice images are processed by Google's API; ensure compliance with data privacy policies
- **API Limits**: Be aware of Google's API usage limits and rate limitations

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "No file uploaded" error | Ensure you've selected an image file before clicking the submit button |
| API key error | Verify your `GOOGLE_API_KEY` is correctly set in the `.env` file |
| Image not displaying | Check that the image format is JPG, JPEG, or PNG |
| Slow responses | Large or complex invoices may take longer to process; be patient |

## Environment Variables

- `GOOGLE_API_KEY`: Your Google Gemini API key (required)

## License

This project is provided as-is for educational and personal use.

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify your Google API key is valid and enabled
3. Ensure all dependencies are correctly installed
4. Check the Streamlit and Google Generative AI documentation

---

**Last Updated**: March 2026