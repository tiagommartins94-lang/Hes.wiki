ITBU Lugares SVG =
VAR TotalEntrada = 120
VAR PercentagemEntrada = 0.70

VAR TotalLugares =
    MAX ( 0, INT ( COALESCE ( TotalEntrada, 0 ) ) )
VAR Percentagem =
    MIN ( 1, MAX ( 0, COALESCE ( PercentagemEntrada, 0 ) ) )
VAR QtdGuardados =
    ROUND ( TotalLugares * Percentagem, 0 )
VAR QtdDisponiveis =
    TotalLugares - QtdGuardados
VAR PctGuardados =
    DIVIDE ( QtdGuardados, TotalLugares, 0 )
VAR PctDisponiveis =
    DIVIDE ( QtdDisponiveis, TotalLugares, 0 )

-- Escolher aleatoriamente o número exato de lugares guardados.
VAR Lugares =
    GENERATESERIES ( 1, TotalLugares, 1 )
VAR LugaresSorteados =
    ADDCOLUMNS ( Lugares, "@Sorteio", RAND () )
VAR IDsGuardados =
    SELECTCOLUMNS (
        TOPN (
            QtdGuardados,
            LugaresSorteados,
            [@Sorteio], ASC,
            [Value], ASC
        ),
        "LugarID", [Value]
    )

-- Dimensões do desenho.
VAR Colunas = 12
VAR Linhas =
    ROUNDUP ( DIVIDE ( TotalLugares, Colunas, 0 ), 0 )
VAR AlturaMapa =
    MAX ( 422, 112 + Linhas * 31 )
VAR AlturaSVG =
    200 + AlturaMapa + 36
VAR YLegenda =
    200 + AlturaMapa - 31

VAR TotalTxt =
    FORMAT ( TotalLugares, "0", "en-US" )
VAR GuardadosTxt =
    FORMAT ( QtdGuardados, "0", "en-US" )
VAR DisponiveisTxt =
    FORMAT ( QtdDisponiveis, "0", "en-US" )
VAR PctGuardadosTxt =
    FORMAT ( PctGuardados, "0.0%", "pt-PT" )
VAR PctDisponiveisTxt =
    FORMAT ( PctDisponiveis, "0.0%", "pt-PT" )
VAR AlturaTxt =
    FORMAT ( AlturaSVG, "0", "en-US" )
VAR AlturaMapaTxt =
    FORMAT ( AlturaMapa, "0", "en-US" )

-- Arcos do gráfico circular.
VAR Perimetro = 2 * PI () * 88
VAR Arco =
    FORMAT ( Perimetro * PctGuardados, "0.000", "en-US" )
VAR Intervalo =
    FORMAT ( Perimetro * ( 1 - PctGuardados ), "0.000", "en-US" )

-- Uma cadeira por lugar.
VAR CadeirasSVG =
    CONCATENATEX (
        Lugares,
        VAR IdLugar = [Value]
        VAR Guardado =
            CONTAINSROW ( IDsGuardados, IdLugar )
        VAR X =
            FORMAT (
                57 + MOD ( IdLugar - 1, Colunas ) * 46,
                "0",
                "en-US"
            )
        VAR Y =
            FORMAT (
                272 + INT ( ( IdLugar - 1 ) / Colunas ) * 31,
                "0",
                "en-US"
            )
        VAR Simbolo =
            IF ( Guardado, "guardado", "disponivel" )
        RETURN
            "<g><title>Lugar "
                & FORMAT ( IdLugar, "0", "en-US" )
                & " - " & Simbolo & "</title>"
                & "<use xlink:href='#" & Simbolo
                & "' x='" & X & "' y='" & Y & "'/></g>",
        "",
        [Value], ASC
    )

VAR SVG =
    "<svg xmlns='http://www.w3.org/2000/svg'
          xmlns:xlink='http://www.w3.org/1999/xlink'
          width='1000' height='" & AlturaTxt & "'
          viewBox='0 0 1000 " & AlturaTxt & "'>"

    & "<defs>
        <g id='guardado'>
            <rect x='3' y='1' width='14' height='12'
                  rx='4' fill='#285D5C'/>
            <rect x='1' y='13' width='18' height='5'
                  rx='2.5' fill='#285D5C'/>
            <path d='M4 18v5M16 18v5M1 9v6M19 9v6'
                  fill='none' stroke='#285D5C'
                  stroke-width='1.7' stroke-linecap='round'/>
            <rect x='7.2' y='6' width='5.6' height='4.5'
                  rx='1' fill='white'/>
            <path d='M8.4 6V4.9a1.6 1.6 0 0 1 3.2 0V6'
                  fill='none' stroke='white' stroke-width='1.1'/>
        </g>
        <g id='disponivel'>
            <rect x='3' y='1' width='14' height='12'
                  rx='4' fill='#D8F5AE' stroke='#688748'/>
            <rect x='1' y='13' width='18' height='5'
                  rx='2.5' fill='#D8F5AE' stroke='#688748'/>
            <path d='M4 18v5M16 18v5M1 9v6M19 9v6M7.5 7h5M10 4.5v5'
                  fill='none' stroke='#688748'
                  stroke-width='1.3' stroke-linecap='round'/>
        </g>
    </defs>"

    & "<g font-family='Segoe UI,Arial,sans-serif'>
        <rect width='1000' height='" & AlturaTxt & "'
              rx='24' fill='#F3F6F1'/>
        <text x='32' y='42' font-size='25'
              font-weight='700' fill='#173B3F'>
            ITBU | Capacidade de lugares
        </text>"

    -- Capacidade total.
    & "<rect x='32' y='66' width='296' height='110'
             rx='18' fill='#173B3F'/>
        <text x='52' y='94' font-size='12'
              fill='#C2D6CD'>CAPACIDADE TOTAL</text>
        <text x='50' y='150' font-size='48'
              font-weight='700' fill='white'>"
            & TotalTxt & "</text>
        <text x='306' y='146' text-anchor='end'
              font-size='15' fill='#C2D6CD'>lugares</text>"

    -- Lugares guardados.
    & "<rect x='344' y='66' width='296' height='110'
             rx='18' fill='white'/>
        <text x='364' y='94' font-size='12'
              fill='#5C7568'>GUARDADOS</text>
        <text x='362' y='150' font-size='48'
              font-weight='700' fill='#173B3F'>"
            & GuardadosTxt & "</text>
        <text x='618' y='146' text-anchor='end'
              font-size='20' font-weight='600' fill='#285D5C'>"
            & PctGuardadosTxt & "</text>"

    -- Lugares disponíveis.
    & "<rect x='656' y='66' width='312' height='110'
             rx='18' fill='#D8F5AE'/>
        <text x='676' y='94' font-size='12'
              fill='#4C6838'>DISPONÍVEIS</text>
        <text x='674' y='150' font-size='48'
              font-weight='700' fill='#173B3F'>"
            & DisponiveisTxt & "</text>
        <text x='946' y='146' text-anchor='end'
              font-size='20' font-weight='600' fill='#355434'>"
            & PctDisponiveisTxt & "</text>"

    -- Mapa de cadeiras.
    & "<rect x='32' y='200' width='608'
             height='" & AlturaMapaTxt & "'
             rx='20' fill='white'/>
        <text x='56' y='232' font-size='20'
              font-weight='600' fill='#173B3F'>Mapa de lugares</text>
        <text x='56' y='253' font-size='12' fill='#687D72'>
            Cada cadeira representa 1 lugar.
        </text>"
    & CadeirasSVG

    & "<g transform='translate(56 "
        & FORMAT ( YLegenda, "0", "en-US" ) & ")'>
        <use xlink:href='#guardado'/>
        <text x='29' y='17' font-size='12'
              fill='#526D64'>Guardado</text>
        <use xlink:href='#disponivel' x='160'/>
        <text x='189' y='17' font-size='12'
              fill='#526D64'>Disponível</text>
    </g>"

    -- Gráfico de percentagem.
    & "<rect x='656' y='200' width='312'
             height='" & AlturaMapaTxt & "'
             rx='20' fill='#173B3F'/>
        <text x='680' y='232' font-size='20'
              font-weight='600' fill='white'>Capacidade reservada</text>
        <text x='680' y='253' font-size='12' fill='#B7D1C6'>"
            & GuardadosTxt & " de " & TotalTxt
            & " lugares guardados</text>

        <circle cx='812' cy='357' r='88'
                fill='none' stroke='#D8F5AE' stroke-width='18'/>
        <circle cx='812' cy='357' r='88'
                fill='none' stroke='#84B2A0' stroke-width='18'
                stroke-dasharray='" & Arco & " " & Intervalo & "'
                transform='rotate(-90 812 357)'/>

        <text x='812' y='368' text-anchor='middle'
              font-size='44' font-weight='700' fill='white'>"
            & PctGuardadosTxt & "</text>
        <text x='812' y='395' text-anchor='middle'
              font-size='14' fill='#B7D1C6'>guardada</text>

        <text x='680' y='490' font-size='13'
              fill='#DBE9E3'>Guardados</text>
        <text x='944' y='490' text-anchor='end'
              font-size='14' font-weight='600' fill='white'>"
            & GuardadosTxt & "</text>

        <text x='680' y='523' font-size='13'
              fill='#DBE9E3'>Disponíveis</text>
        <text x='944' y='523' text-anchor='end'
              font-size='14' font-weight='600' fill='white'>"
            & DisponiveisTxt & "</text>

        <path d='M680 544H944' stroke='#36585A'/>
        <text x='680' y='577' font-size='14' fill='#D8F5AE'>"
            & PctDisponiveisTxt & " da capacidade disponível</text>
        <text x='680' y='600' font-size='12' fill='#B7D1C6'>
            Reservas distribuídas ao acaso.
        </text>
    </g></svg>"

RETURN
    IF (
        TotalLugares = 0,
        BLANK (),
        "data:image/svg+xml;utf8,"
            & SUBSTITUTE (
                SUBSTITUTE ( SVG, "%", "%25" ),
                "#", "%23"
            )
    )