# ApaMic

## Descrição do projeto

O ApaMic é uma ferramenta de processamento de voz para Windows, voltada à comunicação no VRChat e em outros aplicativos que utilizam microfone. O programa permite aplicar efeitos à voz, converter texto em fala (TTS) e reconhecer a fala como texto (STT), combinando o microfone, mensagens digitadas e arquivos de áudio em uma saída de microfone virtual.

A interface organiza essas funções em presets construídos em um editor de nós, no qual as conexões definem o caminho do áudio, do texto e dos controles. Cada preset possui um painel de controles para uso cotidiano e um overlay de desktop personalizável, com botões, ajustes e campos de texto ligados às configurações dos nós.

A síntese de voz utiliza o [Tiny Voca](https://github.com/n4ze3m/tiny-voca) e o [Kokoro-82M](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX), enquanto o reconhecimento de fala utiliza o [Parakeet TDT 0.6B v3](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx). Os modelos acompanham a aplicação e executam localmente na CPU, sem serviços de nuvem. A interface e os recursos de fala são em inglês, e o áudio, os textos, os presets e as gravações permanecem no computador.

A integração opcional com SteamVR oferece teclado, legendas e atalhos em overlays no espaço virtual. A ferramenta também conta com correção de texto e automações por OSC, protocolo utilizado pelo VRChat para comunicação com aplicações externas, restritas a aplicativos no mesmo computador. O programa pode ser utilizado tanto no desktop quanto em realidade virtual.

## Ficha do projeto

### Domínio

O domínio do meu programa é híbrido: ele atua como uma camada embutida (overlay) sobre qualquer jogo no SteamVR, ocupando uma pequena janela visual no espaço 3D, mas dominando o canal de microfone virtual para projetar a voz dentro do mundo do jogo.

### Sentimento

O sentimento que ele busca gerar é o de pertencimento e agência social. Ele elimina o isolamento de quem não pode ou não quer usar a voz física, permitindo que o usuário sinta que realmente habita e participa daquela realidade.

### Teste da tela

Sobre o teste da tela, o programa não funcionaria em um monitor comum porque tirar o visor ou alternar janelas no desktop destruiria a imersão a cada frase. Estar no espaço 3D permite digitar usando a ergonomia natural das mãos e dos controles, mantendo a continuidade da presença virtual.

### Moldura

No meu programa, a moldura é o próprio overlay do SteamVR e a paisagem sonora onde a voz se insere: ele cria uma janela flutuante sobre o jogo ativo para receber o texto, mas rompe essa borda visual ao projetar o áudio diretamente no espaço 3D do ambiente virtual.

### Corpo

Já o corpo tem uma dupla função. Ele é o corpo físico do usuário, que usa as mãos ou os controles em VR para digitar e acionar a ferramenta, mas é principalmente um corpo protético e vocal: o programa empresta uma voz artificial e espacializada ao avatar do jogador, preenchendo a ausência da fala física e permitindo que ele marque presença e se comunique dentro da ilusão do mundo virtual.

### Risco

O risco aqui não é físico, mas perceptivo e social: com vozes cada vez mais naturais, o programa pode enganar os outros jogadores, fazendo-os acreditar que o áudio sintetizado é a voz biológica real do usuário, ao mesmo tempo em que corre o risco oposto de quebrar a ilusão se houver atraso na fala ou artificialidade excessiva.


## Moodboard

![alt text](assets/Moodboard.png)

Inspirações:

O OVR Toolkit utiliza o OpenVR para disponibilizar overlays no SteamVR, reunindo informações e controles como nível de bateria dos rastreadores, relógio e reprodução de música.

O OyasumiVR é uma ferramenta de automação voltada a pessoas que dormem no VRChat. Ao identificar que o usuário adormeceu, o programa reduz o brilho do visor e altera seu status no jogo. Também permite aceitar automaticamente convites de usuários incluídos em uma lista de permissões.

O OVR Advanced Settings amplia as configurações e os recursos de controle do SteamVR, incluindo ferramentas de depuração e ajustes do espaço de jogo. Entre suas funções está o playspace mover, que permite deslocar o espaço virtual por meio de um atalho no controle, como se o usuário segurasse e arrastasse o ambiente ao seu redor.

O XSOverlay oferece uma alternativa ao OVR Toolkit, com uma interface própria e maior foco na visualização e na interação com o desktop por meio de overlays em realidade virtual.


## Mapa de Interação

![alt text](assets/Mapa_de_Interacao.png)

O mapa apresenta a primeira versão da interface dos overlays. Todos podem ser reposicionados no espaço virtual e fixados à cabeça ou a qualquer um dos controles, permitindo adaptar sua disposição ao uso em realidade virtual.

O relógio funciona como uma versão simplificada do menu, exibindo o status do microfone e o preset em uso. Ele reúne os botões mais utilizados em um painel no pulso principal, facilitando o acesso aos controles durante o uso.

O menu reúne todas as opções de controle disponíveis em realidade virtual. Além dos comandos presentes no relógio, oferece botões adicionais e permite alternar entre presets e ocultar as legendas.

As legendas ficam, por padrão, fixadas ao campo de visão do usuário, acompanhando os movimentos da cabeça. Elas exibem, em tempo real, o histórico de textos enviados para conversão em fala (TTS) ou obtidos pelo reconhecimento de fala (STT), permitindo acompanhar a comunicação.