USE locacao_veiculos;

-- =====================================================
-- PARTE 1: MAIS DADOS (rodar UMA vez só)
-- =====================================================

-- Completa os 100 veículos do contrato 006-2026 (prefixos 1004 a 1100)
INSERT INTO veiculo (id_contrato, prefixo, placa, marca, modelo, ano, tipo)
SELECT 1, CAST(x.num AS CHAR), CONCAT('GYN', x.num), 'Fiat', 'Strada', 2025, 'TITULAR'
FROM (
    SELECT 1001 + t.d * 10 + u.d AS num
    FROM (SELECT 0 d UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) t
    CROSS JOIN
         (SELECT 0 d UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) u
) x
WHERE x.num >= 1004
  AND NOT EXISTS (SELECT 1 FROM veiculo v WHERE v.prefixo = CAST(x.num AS CHAR));

-- Segundo veículo reserva
INSERT INTO veiculo (id_contrato, prefixo, placa, marca, modelo, ano, tipo)
VALUES (1, '9002', 'XYZ9K89', 'Fiat', 'Strada', 2025, 'RESERVA');

-- Manutenções de outubro e novembro
INSERT INTO manutencao (id_veiculo, data_inicio, data_fim, dias_parado)
SELECT v.id_veiculo, d.ini, d.fim, DATEDIFF(d.fim, d.ini) + 1
FROM veiculo v
JOIN (
    SELECT '1010' AS p, DATE('2026-10-08') AS ini, DATE('2026-10-10') AS fim
    UNION ALL SELECT '1025', '2026-10-15', '2026-10-19'
    UNION ALL SELECT '1040', '2026-10-20', '2026-10-27'
    UNION ALL SELECT '1055', '2026-11-03', '2026-11-05'
    UNION ALL SELECT '1070', '2026-11-10', '2026-11-16'
    UNION ALL SELECT '1088', '2026-11-18', '2026-11-19'
) d ON d.p = v.prefixo;

-- Substituições: 1010 ficou com a reserva 9001 e 1055 com a 9002
INSERT INTO substituicao (id_manutencao, id_veiculo_reserva)
SELECT m.id_manutencao, r.id_veiculo
FROM manutencao m
JOIN veiculo v ON v.id_veiculo = m.id_veiculo
JOIN veiculo r ON r.prefixo = CASE v.prefixo WHEN '1010' THEN '9001' WHEN '1055' THEN '9002' END
WHERE v.prefixo IN ('1010', '1055');

-- Faturamento (previsto = 100 x 11.513,00 | faturado = previsto - perdas do mês)
UPDATE faturamento SET valor_faturado = 1144392.14 WHERE mes_referencia = '2026-10-01';
INSERT INTO faturamento (id_contrato, mes_referencia, valor_previsto, valor_faturado)
VALUES (1, '2026-11-01', 1151300.00, 1147846.07);

-- =====================================================
-- PARTE 2: RELATÓRIOS (views)
-- =====================================================

-- Relatório 1: detalhe de cada manutenção e a perda
CREATE OR REPLACE VIEW vw_perdas_manutencao AS
SELECT
    m.id_manutencao,
    c.numero AS contrato,
    v.prefixo,
    v.placa,
    m.data_inicio,
    m.data_fim,
    m.dias_parado,
    c.valor_mensal_veiculo AS valor_mensal,
    CASE WHEN s.id_substituicao IS NULL THEN 'Sem reserva' ELSE 'Com reserva' END AS situacao,
    CASE WHEN s.id_substituicao IS NULL
         THEN ROUND(c.valor_mensal_veiculo / 30, 2) * m.dias_parado
         ELSE 0 END AS perda
FROM manutencao m
JOIN veiculo v ON v.id_veiculo = m.id_veiculo
JOIN contrato c ON c.id_contrato = v.id_contrato
LEFT JOIN substituicao s ON s.id_manutencao = m.id_manutencao;

-- Relatório 2: resumo mensal (previsto x perdas x faturado)
CREATE OR REPLACE VIEW vw_resumo_mensal AS
SELECT
    c.numero AS contrato,
    DATE_FORMAT(f.mes_referencia, '%m/%Y') AS mes,
    f.valor_previsto,
    COALESCE((SELECT SUM(p.perda)
              FROM vw_perdas_manutencao p
              WHERE p.contrato = c.numero
                AND DATE_FORMAT(p.data_inicio, '%Y-%m') = DATE_FORMAT(f.mes_referencia, '%Y-%m')), 0) AS perda_total,
    f.valor_faturado,
    f.valor_previsto - f.valor_faturado AS diferenca
FROM faturamento f
JOIN contrato c ON c.id_contrato = f.id_contrato;

-- Relatório 3: visão geral dos contratos
CREATE OR REPLACE VIEW vw_visao_contratos AS
SELECT
    c.numero AS contrato,
    ct.nome AS contratante,
    c.qtd_veiculos AS veiculos_contratados,
    SUM(v.tipo = 'TITULAR') AS veiculos_cadastrados,
    SUM(v.tipo = 'RESERVA') AS veiculos_reserva,
    c.valor_mensal_veiculo AS valor_mensal_por_veiculo,
    c.qtd_veiculos * c.valor_mensal_veiculo AS valor_mensal_previsto
FROM contrato c
JOIN contratante ct ON ct.id_contratante = c.id_contratante
JOIN veiculo v ON v.id_contrato = c.id_contrato
GROUP BY c.id_contrato, c.numero, ct.nome, c.qtd_veiculos, c.valor_mensal_veiculo;

-- Relatório 4: veículos que mais ficaram parados
CREATE OR REPLACE VIEW vw_ranking_parados AS
SELECT
    prefixo,
    placa,
    COUNT(*) AS qtd_manutencoes,
    SUM(dias_parado) AS total_dias_parado,
    SUM(perda) AS total_perda
FROM vw_perdas_manutencao
GROUP BY prefixo, placa
ORDER BY total_perda DESC, total_dias_parado DESC;

-- =====================================================
-- PARTE 3: ver os relatórios (rodar um por vez na demonstração)
-- =====================================================
SELECT * FROM vw_visao_contratos;
SELECT * FROM vw_perdas_manutencao ORDER BY data_inicio;
SELECT * FROM vw_resumo_mensal;
SELECT * FROM vw_ranking_parados;
