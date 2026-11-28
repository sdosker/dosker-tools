# Changelog

Todas as mudanças relevantes deste pacote ficam neste arquivo. O formato segue o
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## [0.12.0] - 2026-11-28

### Adicionado

- **Motion Time** no preview do Animator: num estado com Motion Time, o tempo da animação segue o parâmetro em vez de tocar sozinho, como no jogo. O slider da linha de tempo move o parâmetro.
- Clips que animam uma constraint da Unity num objeto que só tem a VRC Constraint equivalente agora aparecem no preview, convertidos pela mesma tabela que o SDK usa no build.

### Alterado

- O tempo do preview segue o **Loop Time** de cada clip, como no jogo: clips sem loop param no último frame, inclusive dentro de blend trees, e os com loop continuam repetindo. O chip "Repetir" virou **"Recomeçar"**, desligado por padrão, para voltar o estado ao começo quando ele termina.
- Trocar de estado começa a animação do zero.

### Corrigido

- Blend trees ficavam voltando ao começo em vez de parar no fim da animação.
- Os parâmetros da blend tree começam no valor padrão do controller. Antes começavam no valor guardado pelo slider da blend tree, e um `Blend` fixo em 1 começava em 0, deixando uma blend tree Direct sem peso nenhum.
- Objetos movidos por constraints (VRC ou da Unity) voltam à pose original ao parar o preview. Antes, o resultado da constraint com valores animados ficava na cena.
- Dois estados com a mesma animação eram tratados como um só, mantendo o Motion Time, a velocidade e a layer do anterior.

## [0.11.0] - 2026-11-20

### Adicionado

- **VRC Raycast** no Edit mode: com a simulação ligada, a janela roda o `VRCRaycastHandler` do próprio SDK, move a *Result Transform* para o acerto e mostra `_Hit`, `_Ratio` e `_Distance` num cartão novo, com o raio e o ponto de acerto na Scene View. A *Result Transform* volta ao lugar ao parar, salvar, recompilar ou entrar no Play mode.

## [0.10.0] - 2026-11-09

### Adicionado

- **Animator**, um botão na barra do topo ao lado de **Simular PhysBones** e um cartão próprio: mostra no avatar, no Edit mode, o estado, a blend tree ou o clip selecionado no Animator. O controller pode vir de um Full Controller do VRCFury, com os caminhos resolvidos como no build (subindo a partir do objeto, *Rewrite Bindings*, *Root Bindings Apply To Avatar* e a escala da raiz), ou de uma camada do Avatar Descriptor.
- Blend trees mostram os parâmetros, que acompanham o slider da janela Animator, um gráfico 1D ou 2D arrastável e o peso de cada clip, calculado pelo próprio Unity.
- Ligar o **Animator** liga **Simular PhysBones** junto, e os dois rodam na ordem do VRChat: o animator escreve a pose e os PhysBones simulam por cima dela. A pose de repouso da simulação é lida sem o preview, e ligar ou desligar os dois em qualquer ordem não muda o avatar.
- Tudo passa pelo modo de animação do Unity, como o preview da janela Animation: nada é salvo, a cena não fica modificada e tudo volta ao parar, salvar, recompilar, entrar no Play mode ou iniciar um build do VRChat SDK.

## [0.9.0] - 2026-11-09

### Adicionado

- Interface em inglês. O idioma é escolhido uma vez para todos os pacotes do Dosker Tools, em **Tools > Dosker Tools > Language**, em **Preferences > Dosker Tools** ou no botão com o globo. Automático segue o idioma do sistema: fora de português, a interface já abre em inglês.

### Alterado

- Requer `com.dosker.editor-ui` 0.8.0.

### Removido

- O menu de validação. Ele era só para desenvolvimento e agora fica fora do pacote.

## [0.8.2] - 2026-11-07

### Corrigido

- Os **Advanced Parameters** dos receivers voltam a aparecer na interface. O SDK guarda a opção como flags, e a janela
  agora mostra só os parâmetros ativados, um por linha, com o nome que o animator recebe (`{parâmetro}_SenderType`,
  `_SenderVelocity`, `_CollisionTag_{tag}` etc.).

## [0.8.1] - 2026-11-02

### Alterado

- A aba **PhysBone Colliders** conta PhysBones desativados à parte, com aviso e os nomes no tooltip. **Sem uso** agora
  considera a cena inteira, mesmo com **Somente a hierarquia selecionada** ligado, e **Verificar configuração** avisa
  sobre colliders usados só por PhysBones desativados.

### Corrigido

- Objetos com a tag **EditorOnly**, e tudo abaixo deles, deixam de aparecer e de ser simulados, porque o build os remove.

## [0.8.0] - 2026-11-02

### Adicionado

- A simulação roda o `PhysBoneManager` do VRChat SDK no Edit mode, o mesmo solver do Play mode e do Gesture Manager. O
  status mostra **SDK** ou **Aproximada**; o solver aproximado continua como reserva se o SDK não puder iniciar.
- Colliders do Avatar Descriptor (Head, Torso, Hand, Foot e Finger) atuam como senders, com opção para desligar.
- **Tocar com o mouse:** segurar o botão esquerdo sobre um receiver o aciona, com filtro de tag opcional.
- A aba **PhysBone Colliders** lista cada collider com forma, tamanho, marcas e quantos PhysBones o usam.

### Alterado

- Os ossos são pegos pelo próprio osso na Scene View, e não mais por pontos clicáveis. Com o botão esquerdo pressionado,
  o direito posa, como no Play mode. **Grab Movement** e os filtros de Grab e Pose passam a valer.
- Solver aproximado: colisão testa o osso inteiro, com **Bones As Sphere**, e pode alterar o comprimento dentro de Max
  Stretch e Max Squish. Valem também Multi-Child, Ignore Other Phys Bones, as curvas de Stretch, Squish, Stretch Motion
  e Limit Rotation, e o limite de 256 transforms.
- Stretch e Squish movem os ossos, não só os gizmos.
- **Gravity Falloff** é medido em relação à pose de repouso, e `_Angle` usa o osso final.

### Corrigido

- A aba **PhysBone Colliders** abria sem conteúdo.

### Limitações

- Com o solver do SDK, a simulação pausa quando o Unity perde o foco, e o botão de sacudir fica desativado.

## [0.7.0] - 2026-11-01

### Adicionado

- Ossos de Armature Link do VRCFury acompanham o avatar durante a simulação.
- Animações de teste de movimento: parado, andar, correr, agachado, andar agachado, sentado e pular.
- T-pose e A-pose como sequências de alongamento e testes de pernas, tronco e braços, como levantar joelhos, agachamento,
  erguer os braços, abraçar o corpo e torcer o tronco.
- Stretch e Squish, com `_Stretch` e `_Squish`, e Allow Posing, com `_IsPosed`.
- Botão de sacudir, para comparar ajustes com o mesmo impulso.
- Contagem aproximada de transforms, colliders e collision checks.
- Busca, tabela de tags de contacts e verificação da configuração.
- Aviso de campos que não existem na versão instalada do SDK.
- Preferências em `UserSettings` e validação automatizada.

### Alterado

- Stiffness só vale em **Advanced**, e **Immobile World** desconta apenas o deslocamento do avatar.
- Requer `com.dosker.editor-ui` 0.7.0.

## [0.6.2] - 2026-10-31

### Removido

- Aviso sobre IA neste pacote. Ele fica apenas no README principal e na página do listing.

## [0.6.1] - 2026-10-31

### Adicionado

- Aviso de que o projeto foi criado com inteligência artificial.

## [0.6.0] - 2026-10-31

### Alterado

- Primeira versão como pacote VPM, separada do ShaderView.
- Menu movido para `Tools/Dosker Tools/VRChat Edit-Mode Preview`.
