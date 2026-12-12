# Flow-STIC

Launcher experimental para TV Sticks Android, com navegação por controle remoto, favoritos e previsão do tempo. Interface em português, sem anúncios próprios ou SDK de rastreamento.

## Download

[Baixar código-fonte, imagens e testes](Flow-STIC-0.10-source.zip)

[Baixar Flow-STIC 0.10](Flow-STIC-0.10.apk)

SHA-256: `DF935D458C158A8BE52E0359F1D7E4356E9F20136716C9E95F321622975E6D60`

APK de protótipo, não depurável, assinado com chave de desenvolvimento privada ao projeto. Não é uma ROM nem uma atualização do Android. Não altera certificação, DRM ou compatibilidade do Netflix. Compatibilidade validada em um stick identificado como R69-1 e em emulador Android TV; outros modelos precisam de testes.

## Recursos

- Favoritos reorganizáveis: segure OK para adicionar, remover ou mover.
- Transição curta de foco com zoom de 4% e duração de 120 ms.
- Reutilização dos ícones e redução de gravações durante a navegação.
- Grade de 4, 5 ou 6 aplicativos por linha e opções de tamanho dos painéis e favoritos.
- Fundos conforme clima/horário ou escolha manual.
- Cidade manual, previsão de três dias com dias da semana e alertas regionais do INMET na tela inicial.
- Backup local de cidade, favoritos e aparência; importação/exportação depende de seletor de documentos compatível.
- Mantém a tela ligada enquanto o launcher está em primeiro plano. Não substitui correções de firmware para problemas de despertar.

## Instalação

1. Baixe o APK e confira o hash acima.
2. Instale pelo gerenciador de arquivos do aparelho, autorizando essa fonte quando solicitado, ou por ADB:

```sh
adb -s ENDERECO_DO_SEU_DISPOSITIVO install -r Flow-STIC-0.10.apk
```

3. Abra Flow-STIC e escolha a cidade. Em Ajustes, use a opção de escolher a tela inicial se o firmware permitir.
4. Para voltar, escolha o launcher anterior nas configurações do Android. Não desative o launcher original antes de testar o retorno.

Não é necessário root para executar o aplicativo. O instalador não desativa componentes do sistema, não altera o tempo global de suspensão e não instala outros aplicativos. Atualizar com a mesma assinatura preserva as preferências; trocar de assinatura pode exigir desinstalar a versão anterior, apagando seus dados. Guarde um backup fora do app antes disso.

### UniTV e outros aplicativos

Na primeira configuração, o Flow-STIC adiciona o UniTV (`com.global.unitviptv`) aos favoritos se ele já estiver instalado. Também procura Netflix, YouTube e Play Store. Os APKs desses serviços não acompanham o projeto. Instale-os por uma fonte autorizada do fornecedor. Se instalar depois, abra Apps e segure OK para adicionar aos favoritos. A reprodução e a disponibilidade dos serviços dependem de seus próprios aplicativos e contas.

## Privacidade e fontes

A cidade/coordenadas escolhidas são usadas para consultar Open-Meteo e selecionar avisos do INMET. A localização aproximada é opcional; a cidade pode ser informada manualmente. Preferências e cache ficam no aparelho. Backups podem conter coordenadas: não os publique.

- Previsão e geocodificação: [Open-Meteo](https://open-meteo.com/).
- Alertas brasileiros: [INMET](https://avisos.inmet.gov.br/).
- Ícones dos aplicativos são obtidos dos aplicativos instalados; marcas pertencem a seus titulares.
- Fundos foram gerados para o projeto com IA. Não há afiliação com Google, Netflix ou UniTV.

## Compilar no Windows

Requisitos: JDK 17, Android SDK Platform 35 e Build Tools 35.0.0. Configure `JAVA_HOME` e `ANDROID_HOME`. Execute `Build-Direct.ps1`; o script produz um APK sem assinatura em `build/Flow-STIC-0.10-unsigned.apk`. Assine com uma chave sua usando apksigner. Nenhuma chave ou senha de assinatura é distribuída.

## Testes e limitações

Verificações automatizadas cobrem validação de backups, classificação de alertas, geometria e datas. Navegação, foco, layouts, backup local e dormir/despertar por comando foram testados no emulador. A versão 0.10 foi instalada no stick e a navegação foi verificada por ADB. Não há benchmark de FPS nem garantia de compatibilidade universal. O despertar com controle físico e o uso prolongado continuam em avaliação.

Para relatar um problema, informe modelo real, versão do Android e passos para reproduzir. Remova IPs, contas, coordenadas e outros dados pessoais de logs e capturas.

## Licença

Uma licença de redistribuição do código ainda não foi escolhida pelo autor. A publicação do código não concede automaticamente uma licença de uso ou redistribuição. Dependências, dados externos e marcas conservam seus próprios termos.

