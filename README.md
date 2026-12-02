# 3D - Animação 3D com Captura de Movimento

**Disciplina:** Modelagem e Construção de Aplicações 3D  
**Integrante(s):** Nadya Eduarda Novaes Muniz e Lana Mara Quintiliano Pereira

## Sobre o Projeto

Nesta atividade prática, desenvolvemos uma animação 3D utilizando captura de movimento (*motion capture*) aplicada a um personagem modelado. O fluxo de trabalho foi realizado seguindo as etapas abaixo:

1. **Captura de Movimento (Rokoko Video e Rokoko Studio):** Utilizamos um vídeo de dança retirado do TikTok na plataforma **Rokoko Video** para extrair automaticamente os dados de movimento e o esqueleto da coreografia. Em seguida, acessamos o projeto pelo aplicativo **Rokoko Studio** para exportar a animação no formato `.fbx`.
2. **Modelo 3D (Mixamo):** Baixamos o modelo base de uma personagem humanaide já com malha e esqueleto estruturados através da plataforma **Mixamo**.
3. **Integração e Retargeting no Blender:** Instalamos o **add-on Rokoko Studio Live** no **Blender** para habilitar a transferência de movimentos. Importamos tanto o esqueleto animado do Rokoko quanto o modelo da personagem e utilizamos a ferramenta de *retargeting* do add-on para vincular a animação da dança ao esqueleto da personagem.
4. **Cenário, Iluminação e Renderização:** Configuramos o ambiente com iluminação de estúdio utilizando um mapa **HDRI** obtido no site **Poly Haven**, deixando o fundo branco limpo. Também adicionamos um plano abaixo da personagem para projetar suas sombras de forma realista, ajustamos o enquadramento da câmera e realizamos a renderização final da animação em formato **MP4**.
