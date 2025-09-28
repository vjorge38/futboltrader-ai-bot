# futboltrader-ai-bot
Mis apuestas seguras!
import logging
from telegram import Update
from telegram.ext import Application, CommandHandler, ContextTypes

# Activa logs para debug
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 🔑 Tu token del bot
TOKEN = "8452396681:AAGXRtKzYrqrWLVk8InzgDzqbUmriP5oaIQ"

# --- Comandos ---
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("🤖 FutbolTrader AI está activo.\nUsa /soporte para ver comandos.")

async def soporte(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("""
🛠️ Comandos disponibles:
/start → Inicia el sistema
/soporte → Lista de comandos
/retroalimentacion → Resumen de jugadas
/analisis → Análisis de partidos
/probabilidad → Probabilidades de goles
/botoff → Apaga el bot
""")

async def retroalimentacion(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("📊 Retroalimentación del sistema (demo).")

# --- Main ---
def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("soporte", soporte))
    app.add_handler(CommandHandler("retroalimentacion", retroalimentacion))
    app.run_polling()

if __name__ == "__main__":
    main()