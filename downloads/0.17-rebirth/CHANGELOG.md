# Echoes of Ruin — Alpha 0.17-dev Rebirth

Build de avaliação para Windows x64. A execução nativa em Windows e a verificação com Defender ainda estão pendentes. Antes de jogar, faça uma cópia de seu perfil da 0.16. Extraia o ZIP em uma pasta nova e mantenha o EXE e o PCK juntos.

## Changelog e decisões
1. Auditoria estática descrita em AUDITORIA.md. Branch alpha-017-rebirth. Mantidos saves, seis regiões, trilha, controles remapeáveis, slots de armas e fitas de Ecos.
2. locomotion.gd separa a resposta do controle da simulação. Zona morta radial de 22% remapeada continuamente, primeiro passo de até 1,52 px, corrida de 2,1 px por passo, parada imediata e limite por eixo. Dash preserva os 11 passos. A câmera mantém a arena quase fixa com compensação suave e mira local. Reduzir flashes desliga o deslocamento gradual. feel.gd guarda até oito impactos durante 26 passos e prioriza os mais recentes por área. Dano normal, crítico com exclamação e cruzado com sinal de soma. Tremor e pausa visual existentes continuam configuráveis.
3. pose.gd usa distância entre amostras para o ciclo de passada. Sem equipamento, o ataque inicial de arco na ressonância passa a mostrar o arco. O atlas existente fornece corpo e cachecol para a memória em last_memory.gd. Onze máscaras desenhadas em glyphs.gd para uso na interface.
4. painter.gd e abyss.gd separam vida, objetivo e abates da faixa inferior de recargas, arma e vínculos. A opção HUD ajusta a faixa inferior em 85, 100 ou 115% e o fundo em 50, 75 ou 100%. Preferências opcionais validadas em archive.gd. Tempo de desafio decorrido substitui a contagem de travessia nas provas. Vínculos mostram efeito, nível, combinação e projeção; loot automático informa família e bônus, bolsa lotada informa conversão. Evitada a repetição da prévia da fita por alvo marcado. Sem alegação de ganho de FPS.
5. Diálogos PT/EN apresentam Aeron, Lyra, Véspera e a Mariposa. O Eco segue o protagonista com atraso na cena. No primeiro capítulo, cada vestígio concede cinco segundos de projeção, respeitando durações maiores. Pistas já recolhidas não interceptam outra interação.
6. Reflexo gélido completa o par Bastião + Condutor. Tiros devolvidos pela esquiva do Eco retardam alvos comuns por 45 passos. O pool limpa a marca na reutilização. Espelho dispara no quinto ataque gravado. As cartas explicitam Anel e Feixe.
7. Corrigidos o formato da prévia e a contaminação do teste equipment15 por perfil de execução anterior. Arquivos de teste e produção excluídos pelo preset. Nova versão no menu e nos créditos.


SHA-256 do ZIP

`e1455eac334b8c6581f5193cdd8829ecc5d607369fcaf1c647b71361eea5aad8`
