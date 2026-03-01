Assistente de Voz Inteligente com Wisper e Gemini

Projeto Final
https://colab.research.google.com/drive/1FPP6imnLOq5JXEFO_VHspZxENdSPxxDC?usp=sharing

Este projeto demonstra a criação de um assistente de voz interativo, 
capaz de ouvir comandos do usuário, processá-los com inteligência artificial e responder de forma audível. 
As principais funcionalidades incluem:

Gravação de Áudio: Captura a entrada de voz do usuário diretamente no ambiente do Colab.
Transcrição com Whisper: Utiliza o modelo avançado de reconhecimento de fala da OpenAI para transcrever o áudio gravado em texto.
Processamento de Linguagem Natural com Gemini: Envia a transcrição para a API do Google Gemini, que gera respostas inteligentes e 
contextuais.
Síntese de Voz com gTTS: Converte a resposta textual do Gemini em áudio, usando a biblioteca Google Text-to-Speech (gTTS),
para uma experiência de usuário completa.

Funcionalidades

Este projeto implementa um assistente de voz completo, integrando diversas tecnologias para proporcionar uma experiência interativa.
As principais funcionalidades são:

Gravação de Áudio: O assistente utiliza código JavaScript para capturar a entrada de voz do usuário diretamente no navegador, 
transformando-a em um arquivo de áudio (.wav). Isso permite que o usuário interaja de forma natural, falando suas perguntas ou comandos.

Transcrição com Whisper (OpenAI): O arquivo de áudio gravado é então processado pelo modelo de reconhecimento de fala Whisper da OpenAI.
Este modelo avançado converte o áudio em texto com alta precisão, mesmo em ambientes com ruído ou com diferentes sotaques. 
A transcrição resultante é utilizada como entrada para a etapa seguinte.

Processamento de Linguagem Natural com Gemini (Google): O texto transcrito pelo Whisper é enviado para a API do Google Gemini. 
O Gemini, um modelo de linguagem grande e multimodal, analisa a entrada, compreende a intenção do usuário e 
gera uma resposta inteligente e contextualmente relevante. Esta etapa é o "cérebro" do assistente, responsável por fornecer 
informações, responder perguntas e manter a conversação.

Síntese de Voz com gTTS: Finalmente, a resposta gerada pelo Gemini é convertida de texto para fala utilizando a biblioteca gTTS 
(Google Text-to-Speech). A gTTS sintetiza o texto em um arquivo de áudio, que é então reproduzido para o usuário, completando o 
ciclo de interação por voz.

Tecnologias Utilizadas

Este projeto utiliza as seguintes tecnologias e bibliotecas Python para oferecer uma experiência interativa de reconhecimento e s
íntese de fala:

Google Colab: Ambiente de desenvolvimento baseado em nuvem que permite executar notebooks Jupyter. Foi essencial para desenvolver e
demonstrar o projeto, fornecendo acesso a GPUs e um ambiente configurável.
Whisper (OpenAI): Uma biblioteca de reconhecimento automático de fala (ASR) robusta e de código aberto desenvolvida pela OpenAI.
No projeto, o Whisper é utilizado para transcrever o áudio gravado pelo usuário em texto.
google-generativeai (Google Gemini API): O Python SDK para a API do Google Gemini. Esta biblioteca é usada para interagir com os
modelos generativos do Gemini (como o gemini-flash-latest), permitindo gerar respostas textuais com base na transcrição do áudio do
usuário.
gTTS (Google Text-to-Speech): Uma biblioteca Python que interage com a API de Text-to-Speech do Google para converter texto em fala.
No contexto deste projeto, o gTTS é empregado para sintetizar a resposta gerada pelo modelo Gemini em áudio, que é então reproduzida
para o usuário.

Como Usar o Projeto

Explicar como usar o assistente de voz, desde a gravação do áudio, passando pela transcrição e interação com o Gemini, até a reprodução
da resposta sintetizada.

Instructions
Inicie a gravação de áudio: Execute a célula de código responsável por gravar o áudio. O assistente de voz irá "ouvir" por um
período de tempo predefinido (padrão de 5 segundos), gravando sua voz. Uma vez concluída, o áudio será salvo localmente e reproduzido 
automaticamente para sua verificação.
Transcreva o áudio: Execute a célula de código que utiliza o modelo Whisper para transcrever o áudio gravado para texto. 
A transcrição será exibida no output da célula.
Interaja com o Gemini: Com a transcrição em mãos, execute a célula de código que envia este texto para a API do Google Gemini.
O Gemini processará a entrada e gerará uma resposta textual, que será exibida no output.
Ouça a resposta: Finalmente, execute a célula de código que utiliza a biblioteca gTTS para converter a resposta textual do Gemini
em um arquivo de áudio. Este arquivo de áudio será automaticamente reproduzido, permitindo que você ouça a resposta do 
assistente de voz.
