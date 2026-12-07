import asyncio
import os
import discord
from discord import app_commands
from discord.ext import commands

# ==============================================================================
# CONFIGURAÇÕES DO SERVIDOR E CANAIS
# ==============================================================================
TOKEN = "SEU_TOKEN_AQUI"

# IDs dos canais privados dos Jogadores Fundadores que receberão TODAS as fichas
# Exemplo: [123456789012345678, 987654321098765432]
CANAIS_FUNDADORES = [
    123456789012345678,  # Canal Privado Fundador 1
    234567890123456789,  # Canal Privado Fundador 2
]

# (Opcional) Caso cada fundador tenha um canal mapeado pelo próprio ID de usuário:
# MAPA_CANAIS_PRIVADOS = {
#     ID_DO_USUARIO_FUNDADOR_1: ID_DO_CANAL_PRIVADO_1,
#     ID_DO_USUARIO_FUNDADOR_2: ID_DO_CANAL_PRIVADO_2,
# }


# ==============================================================================
# FORMULÁRIO DE COLETA (MODAL)
# ==============================================================================
class FichaModal(discord.ui.Modal, title="Registro de Personagem"):
    nome = discord.ui.TextInput(
        label="Nome do Jogador / Personagem",
        placeholder="Ex: Arthur Pendragon",
        required=True,
        max_length=80,
    )
    numero_jogador = discord.ui.TextInput(
        label="Número do Jogador",
        placeholder="Ex: #04 ou +55 11 99999-9999",
        required=True,
        max_length=30,
    )
    idade = discord.ui.TextInput(
        label="Idade",
        placeholder="Ex: 24 anos",
        required=True,
        max_length=20,
    )
    classe = discord.ui.TextInput(
        label="Classe do Personagem",
        placeholder="Ex: Ocultista / Guerreiro / Especialista",
        required=True,
        max_length=50,
    )
    objetivo = discord.ui.TextInput(
        label="Objetivo no Jogo",
        style=discord.TextStyle.paragraph,
        placeholder="Descreva a motivação principal do seu personagem...",
        required=True,
        max_length=500,
    )

    async def on_submit(self, interaction: discord.Interaction):
        # 1. Coloca o bot em modo de espera específico para este usuário enviar a imagem
        await interaction.response.send_message(
            f"✅ Dados de texto recebidos, **{self.nome.value}**!\n"
            "📸 **Agora, envie a IMAGEM do seu personagem aqui neste chat** (você tem 3 minutos).\n"
            "*(A mensagem será apagada automaticamente após o registro para manter o canal limpo.)*",
            ephemeral=True,
        )

        def check_imagem(msg: discord.Message):
            return (
                msg.author.id == interaction.user.id
                and msg.channel.id == interaction.channel.id
                and len(msg.attachments) > 0
                and msg.attachments[0].content_type
                and msg.attachments[0].content_type.startswith("image/")
            )

        try:
            # Bot aguarda o envio da imagem pelo jogador
            mensagem_imagem = await interaction.client.wait_for(
                "message", timeout=180.0, check=check_imagem
            )
            url_imagem = mensagem_imagem.attachments[0].url

            # Monta o cartão visual (Embed) com todas as informações
            embed = discord.Embed(
                title=f"📜 Novo Registro: {self.nome.value}",
                description=f"Enviado por: {interaction.user.mention} (`{interaction.user.id}`)",
                color=discord.Color.dark_gold(),
            )
            embed.add_field(
                name="🔢 Número do Jogador",
                value=self.numero_jogador.value,
                inline=True,
            )
            embed.add_field(
                name="🎂 Idade", value=self.idade.value, inline=True
            )
            embed.add_field(
                name="⚔️ Classe", value=self.classe.value, inline=True
            )
            embed.add_field(
                name="🎯 Objetivo no Jogo",
                value=self.objetivo.value,
                inline=False,
            )
            embed.set_image(url=url_imagem)
            embed.set_footer(
                text="Status: Aguardando avaliação dos Fundadores"
            )

            # 2. Envia para o canal de privacidade de cada Jogador Fundador
            enviados = 0
            for canal_id in CANAIS_FUNDADORES:
                canal = interaction.client.get_channel(canal_id)
                if canal:
                    await canal.send(embed=embed)
                    enviados += 1

            # Tenta apagar a imagem enviada no chat público para privacidade
            try:
                await mensagem_imagem.delete()
            except discord.Forbidden:
                pass  # Caso o bot não tenha permissão de Gerenciar Mensagens

            # Confirma para o usuário e volta ao modo de espera passivo
            await interaction.followup.send(
                f"🔒 **Registro concluído!** Suas informações e imagem foram enviadas com sucesso para os canais privados dos **{enviados}** Jogadores Fundadores.",
                ephemeral=True,
            )

        except asyncio.TimeoutError:
            await interaction.followup.send(
                "⏰ **Tempo esgotado!** Você não enviou a imagem dentro de 3 minutos. Clique no botão de registro novamente para recomeçar.",
                ephemeral=True,
            )


# ==============================================================================
# BOTÃO PERSISTENTE (MODO ESPERA CONTÍNUO)
# ==============================================================================
class PainelRegistroView(discord.ui.View):

    def __init__(self):
        # timeout=None garante que o botão nunca expire enquanto o bot estiver online
        super().__init__(timeout=None)

    @discord.ui.button(
        label="Iniciar Cadastro de Personagem",
        style=discord.ButtonStyle.primary,
        emoji="📝",
        custom_id="botao_cadastro_rpg_persistente",
    )
    async def iniciar_cadastro(
        self, interaction: discord.Interaction, button: discord.ui.Button
    ):
        await interaction.response.send_modal(FichaModal())


# ==============================================================================
# INICIALIZAÇÃO DO BOT
# ==============================================================================
class CadastroBot(commands.Bot):

    def __init__(self):
        intents = discord.Intents.default()
        intents.message_content = True  # Necessário para detectar o anexo da imagem
        super().__init__(command_prefix="!", intents=intents)

    async def setup_hook(self):
        # Registra a View persistente para funcionar mesmo após reiniciar o bot
        self.add_view(PainelRegistroView())
        await self.tree.sync()

    async def on_ready(self):
        # Define o status do bot como Modo de Espera
        await self.change_presence(
            status=discord.Status.idle,
            activity=discord.Activity(
                type=discord.ActivityType.watching,
                name="novos registros em modo de espera...",
            ),
        )
        print(f"Bot conectado como {self.user} | Em modo de espera ativo.")


bot = CadastroBot()


@bot.tree.command(
    name="painel_cadastro",
    description="Envia o botão fixo de cadastro de personagens neste canal.",
)
@app_commands.checks.has_permissions(administrator=True)
async def painel_cadastro(interaction: discord.Interaction):
    embed = discord.Embed(
        title="🛡️ Recrutamento e Registro de Personagens",
        description=(
            "Clique no botão abaixo para preencher sua ficha inicial.\n\n"
            "**Informações necessárias:**\n"
            "• Nome\n"
            "• Número do Jogador\n"
            "• Idade\n"
            "• Classe do Personagem\n"
            "• Objetivo no Jogo\n"
            "• Imagem do Personagem *(enviada logo após o formulário)*"
        ),
        color=discord.Color.blurple(),
    )
    await interaction.channel.send(embed=embed, view=PainelRegistroView())
    await interaction.response.send_message(
        "Painel criado com sucesso!", ephemeral=True
    )


bot.run(TOKEN)
