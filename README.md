A Telegram AI assistant workflow in n8n that handles text, voice, and image messages:
<img width="859" height="382" alt="image" src="https://github.com/user-attachments/assets/ad0add60-a5ab-462d-b809-7b6901fccf35" />
<ul>
  <li><strong>Telegram Trigger:</strong> Receives messages.</li>
  <li><strong>Switch Node:</strong> Detects message type (Text, Voice, Image).</li>
  <li><strong>Set / Telegram1 / OpenAI:</strong> Transcribes voice or prepares text.</li>
  <li><strong>AI Agent (LangChain + Google Gemini):</strong> Generates AI responses.</li>
  <li><strong>Simple Memory:</strong> Maintains context for conversations.</li>
  <li><strong>OpenAI2 / Code / Edit Fields:</strong> Analyzes images.</li>
  <li><strong>If / OpenAI1 / Telegram2 / Telegram:</strong> Sends responses as text or voice.</li>
</ul>


