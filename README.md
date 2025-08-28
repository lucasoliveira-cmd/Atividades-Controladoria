<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel de Controle da Controladoria</title>
    <!-- Carrega o Tailwind CSS para estilização -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Carrega a biblioteca Chart.js para o gráfico de barras -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Carrega o Chart.js DataLabels para os rótulos no gráfico -->
    <script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-datalabels"></script>
    <style>
        /* Estilo para a fonte e o fundo */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        /* Estilos personalizados para os botões */
        .tab-button {
            transition: all 0.3s ease;
        }
        .tab-button.active {
            transform: scale(1.05);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <!-- Container Principal do Painel -->
    <div class="max-w-7xl mx-auto bg-white rounded-2xl shadow-xl p-6 sm:p-10 border border-gray-200">
        <!-- Título do Painel -->
        <h1 class="text-3xl sm:text-4xl font-extrabold text-gray-900 text-center mb-2">Painel de Demandas da Controladoria</h1>
        <p class="text-center text-gray-500 mb-8 sm:mb-12">Visualize as atividades, demandas e carga de trabalho do setor.</p>

        <!-- Navegação entre as vistas -->
        <div class="flex flex-col sm:flex-row justify-center items-center gap-4 sm:gap-6 mb-8">
            <button id="btn-geral" class="tab-button bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-full shadow-lg transform active">
                Visão Geral do Setor
            </button>
            <div class="flex flex-wrap justify-center gap-3">
                <button id="btn-minhas-demandas" class="tab-button bg-gray-200 hover:bg-gray-300 text-gray-800 font-bold py-3 px-6 rounded-full shadow-lg">
                    Minhas Demandas
                </button>
            </div>
        </div>

        <!-- Seção de Filtro (Dropdown) para "Minhas Demandas" -->
        <div id="filter-section" class="mb-8 hidden">
            <label for="collaborator-select" class="block text-lg font-medium text-gray-700 mb-2">Selecione o Colaborador:</label>
            <select id="collaborator-select" class="block w-full sm:w-1/2 p-3 border border-gray-300 rounded-lg shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="Samara">Samara</option>
                <option value="Lucas">Lucas</option>
                <option value="Leticia">Leticia</option>
            </select>
        </div>
        
        <!-- Formulário para Inserir Novos Dados -->
        <div class="bg-gray-100 rounded-lg p-6 shadow-inner border border-gray-200 mb-8">
            <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Adicionar Nova Demanda</h2>
            <form id="add-demand-form" class="space-y-4">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label for="processo_id" class="block text-sm font-medium text-gray-700">ID do Processo (Ex: P10)</label>
                        <input type="text" id="processo_id" name="processo_id" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50" required>
                    </div>
                    <div>
                        <label for="nome_processo" class="block text-sm font-medium text-gray-700">Nome do Processo</label>
                        <input type="text" id="nome_processo" name="nome_processo" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50" required>
                    </div>
                </div>
                <div>
                    <label for="periodo_dias" class="block text-sm font-medium text-gray-700">Período (Ex: Dias 1 ao 15)</label>
                    <input type="text" id="periodo_dias" name="periodo_dias" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50" required>
                </div>
                <div>
                    <label for="colaboradores" class="block text-sm font-medium text-gray-700">Colaboradores (Separar com "e" ou ">")</label>
                    <input type="text" id="colaboradores" name="colaboradores" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50" required>
                </div>
                <div class="text-center">
                    <button type="submit" class="w-full sm:w-auto px-6 py-3 border border-transparent rounded-full shadow-sm text-base font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 transition duration-150 ease-in-out">
                        Adicionar Demanda
                    </button>
                </div>
            </form>
        </div>

        <!-- Área de Conteúdo Dinâmico -->
        <div id="content-area">
            <!-- O conteúdo será injetado aqui pelo JavaScript -->
        </div>

    </div>

    <script>
        // Dados brutos de demandas detalhadas. A codificação é importante para caracteres especiais.
        const demandasDetalhamento = [
            { id: 1, processo: "P 1", nome_processo: "Geração e Controle Orçamentário", etapa: "Desenvolvimento", colaborador: "Lucas > Samara", url: "" },
            { id: 2, processo: "P 1", nome_processo: "Geração e Controle Orçamentário", etapa: "Apresentação do Orçamento e Aprovação", colaborador: "Lucas", url: "" },
            { id: 3, processo: "P 1", nome_processo: "Geração e Controle Orçamentário", etapa: "Monitoramento do Orçamento", colaborador: "Lucas > Samara > Leticia", url: "" },
            { id: 4, processo: "P 2", nome_processo: "Fechamento da Contabilidade de Custo", etapa: "Operação de Fechamento", colaborador: "Samara e Leticia", url: "" },
            { id: 5, processo: "P 2", nome_processo: "Fechamento da Contabilidade de Custo", etapa: "Análise do Fechamento", colaborador: "Lucas > Samara", url: "" },
            { id: 6, processo: "P 3", nome_processo: "Desenvolvimento e Controle do Planejamento Estratégico", etapa: "Desenvolvimento", colaborador: "Lucas > Samara", url: "" },
            { id: 7, processo: "P 3", nome_processo: "Desenvolvimento e Controle do Planejamento Estratégico", etapa: "Acompanhamento", colaborador: "Lucas > Samara", url: "" },
            { id: 8, processo: "P 3", nome_processo: "Desenvolvimento e Controle do Planejamento Estratégico", etapa: "Preenchimento de informações", colaborador: "Leticia > Samara", url: "" },
            { id: 9, processo: "P 4", nome_processo: "Modelagem e Apresentação de Resultados Econômicos/Financeiros/Patrimoniais", etapa: "Desenvolvimento", colaborador: "Lucas > Samara", url: "" },
            { id: 10, processo: "P 4", nome_processo: "Modelagem e Apresentação de Resultados Econômicos/Financeiros/Patrimoniais", etapa: "Apresentação", colaborador: "Lucas", url: "" },
            { id: 11, processo: "P 5", nome_processo: "Geração e Controle dos Custos dos Produtos", etapa: "Desenvolvimento", colaborador: "Samara > Leticia", url: "" },
            { id: 12, processo: "P 5", nome_processo: "Geração e Controle dos Custos dos Produtos", etapa: "Auditorias", colaborador: "Leticia > Samara", url: "" },
            { id: 13, processo: "P 6", nome_processo: "Desenvolvimento e Controle do Sistema de Preço de Venda", etapa: "Desenvolvimento", colaborador: "Lucas > Samara", url: "" },
            { id: 14, processo: "P 6", nome_processo: "Desenvolvimento e Controle do Sistema de Preço de Venda", etapa: "Manutenção", colaborador: "Lucas > Samara", url: "" },
            { id: 15, processo: "P 6", nome_processo: "Desenvolvimento e Controle do Sistema de Preço de Venda", etapa: "Acompanhamento", colaborador: "Lucas > Samara > Leticia", url: "" },
            { id: 16, processo: "P 6", nome_processo: "Desenvolvimento e Controle do Sistema de Preço de Venda", etapa: "Auditoria", colaborador: "Leticia > Samara", url: "" },
            { id: 17, processo: "P 7", nome_processo: "Geração de Indicadores da Corporação", etapa: "Desenvolvimento", colaborador: "Lucas > Samara", url: "" },
            { id: 18, processo: "P 8", nome_processo: "Controle e Auditoria de Estoque", etapa: "Geração de Movimentos", colaborador: "Leticia > Samara", url: "" },
            { id: 19, processo: "P 9", nome_processo: "PayBack e Controle de Projetos", etapa: "Desenvolvimento", colaborador: "Lucas", url: "" },
            { id: 20, processo: "P 9", nome_processo: "PayBack e Controle de Projetos", etapa: "Apresentação", colaborador: "Lucas", url: "" },
        ];

        // Dados brutos de processos gerais
        const processosGerais = [
            { processo_id: "P 1", nome_processo: "Geração e Controle Orçamentário", periodo: "Dias 1 ao 10", colaboradores: "Samara e Leticia" },
            { processo_id: "P 2", nome_processo: "Fechamento da Contabilidade de Custo", periodo: "Dias 1 ao 12", colaboradores: "Samara e Leticia" },
            { processo_id: "P 3", nome_processo: "Desenvolvimento e Controle do Planejamento Estratégico", periodo: "Dias 1 ao 13", colaboradores: "Lucas, Samara e Leticia" },
            { processo_id: "P 4", nome_processo: "Modelagem e Apresentação de Resultados Econômicos/Financeiros/Patrimoniais", periodo: "Dias 7 ao 12", colaboradores: "Lucas" },
            { processo_id: "P 5", nome_processo: "Geração e Controle dos Custos dos Produtos", periodo: "Dias 7 ao 14", colaboradores: "Samara e Leticia" },
            { processo_id: "P 6", nome_processo: "Desenvolvimento e Controle do Sistema de Preço de Venda", periodo: "Dias 15 ao 30", colaboradores: "Lucas, Samara e Leticia" },
            { processo_id: "P 7", nome_processo: "Geração de Indicadores da Corporação", periodo: "Dias 15 ao 30", colaboradores: "Lucas e Samara" },
            { processo_id: "P 8", nome_processo: "Controle e Auditoria de Estoque", periodo: "Dias 25 até o dia 5 do mês seguinte", colaboradores: "Samara e Leticia" },
            { processo_id: "P 9", nome_processo: "PayBack e Controle de Projetos", periodo: "Mês todo", colaboradores: "Lucas" },
        ];

        // Mapeia os colaboradores com suas demandas e conta a carga de trabalho
        let colaboradores = {};

        const refreshData = () => {
            colaboradores = {};
            demandasDetalhamento.forEach(demanda => {
                const nomes = demanda.colaborador.replace(/ e /g, ' > ').split('>').map(nome => nome.trim());
                nomes.forEach(nome => {
                    if (nome) {
                        if (!colaboradores[nome]) {
                            colaboradores[nome] = { demandas: [], count: 0 };
                        }
                        colaboradores[nome].demandas.push(demanda);
                        colaboradores[nome].count++;
                    }
                });
            });
        };

        refreshData(); // Inicializa os dados

        // Seleciona os elementos do DOM
        const contentArea = document.getElementById('content-area');
        const btnGeral = document.getElementById('btn-geral');
        const btnMinhasDemandas = document.getElementById('btn-minhas-demandas');
        const collaboratorSelect = document.getElementById('collaborator-select');
        const filterSection = document.getElementById('filter-section');
        const addDemandForm = document.getElementById('add-demand-form');

        // Função para alternar a classe 'active' dos botões
        const setActiveButton = (activeButton) => {
            [btnGeral, btnMinhasDemandas].forEach(btn => {
                btn.classList.remove('active', 'bg-blue-600', 'hover:bg-blue-700', 'text-white');
                btn.classList.add('bg-gray-200', 'hover:bg-gray-300', 'text-gray-800');
            });
            activeButton.classList.add('active', 'bg-blue-600', 'hover:bg-blue-700', 'text-white');
            activeButton.classList.remove('bg-gray-200', 'hover:bg-gray-300', 'text-gray-800');
        };

        // Função para extrair os dias de início e fim
        const parsePeriodo = (periodo) => {
            const match = periodo.match(/Dias (\d+) ao (\d+)/);
            if (match) {
                return { start: parseInt(match[1]), end: parseInt(match[2]) };
            }
            if (periodo.includes("até o dia")) {
                const parts = periodo.match(/Dias (\d+) at. o dia (\d+) do m.s seguinte/);
                if (parts) {
                    const startDay = parseInt(parts[1]);
                    const endDay = parseInt(parts[2]);
                    // Simula um período que passa por dois meses
                    return { start: startDay, end: 30 + endDay };
                }
            }
            if (periodo === "Mês todo") {
                return { start: 1, end: 30 };
            }
            return { start: 0, end: 0 };
        };

        // Função para renderizar a visão geral
        const renderGeralView = () => {
            filterSection.classList.add('hidden');
            refreshData(); // Atualiza os dados antes de renderizar
            let htmlContent = `
                <div class="space-y-12">
                    <!-- Tabela e Gráfico de Carga de Trabalho -->
                    <div class="flex flex-col md:flex-row items-stretch md:items-start justify-around gap-8">
                        <!-- Tabela de Carga de Trabalho -->
                        <div class="w-full md:w-1/2 bg-gray-50 rounded-lg p-6 shadow-md border border-gray-100 flex-1 flex flex-col">
                            <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Avaliação da Carga de Trabalho</h2>
                            <p class="text-gray-600 mb-4 text-center">Número total de demandas detalhadas por colaborador.</p>
                            <div class="overflow-x-auto flex-1 flex flex-col justify-center">
                                <table id="demandasTable" class="min-w-full divide-y divide-gray-200 shadow-sm rounded-lg">
                                    <thead class="bg-gray-200">
                                        <tr>
                                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider rounded-tl-lg">Colaborador</th>
                                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider rounded-tr-lg">Número de Demandas</th>
                                        </tr>
                                    </thead>
                                    <tbody class="bg-white divide-y divide-gray-200">
            `;
            const sortedColaboradores = Object.keys(colaboradores).sort((a, b) => colaboradores[b].count - colaboradores[a].count);
            sortedColaboradores.forEach(nome => {
                htmlContent += `
                    <tr>
                        <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${nome}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${colaboradores[nome].count}</td>
                    </tr>
                `;
            });
            htmlContent += `
                                    </tbody>
                                </table>
                            </div>
                        </div>

                        <!-- Gráfico de Barras -->
                        <div class="w-full md:w-1/2 bg-gray-50 rounded-lg p-6 shadow-md border border-gray-100 flex-1 flex flex-col">
                            <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Demandas por Colaborador</h2>
                            <div class="h-full w-full flex-1 min-h-[200px]">
                                <canvas id="demandasChart"></canvas>
                            </div>
                        </div>
                    </div>

                    <!-- Tabela de Cronograma do Setor (visível apenas em mobile) -->
                    <div class="bg-gray-50 rounded-lg p-6 shadow-md border border-gray-100 block mt-12">
                        <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Tabela de Cronograma (Completa)</h2>
                        <p class="text-gray-600 mb-4 text-center">Período de cada processo geral e os colaboradores responsáveis.</p>
                        <div class="overflow-x-auto">
                            <table class="min-w-full divide-y divide-gray-200 shadow-sm rounded-lg">
                                <thead class="bg-gray-200">
                                    <tr>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider rounded-tl-lg">Processo</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">Nome do Processo</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider">Período</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-700 uppercase tracking-wider rounded-tr-lg">Colaboradores</th>
                                    </tr>
                                </thead>
                                <tbody class="bg-white divide-y divide-gray-200">
            `;
            processosGerais.forEach(processo => {
                htmlContent += `
                    <tr>
                        <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${processo.processo_id}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${processo.nome_processo}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${processo.periodo}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${processo.colaboradores}</td>
                    </tr>
                `;
            });
            htmlContent += `
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Gráfico de Gantt do Cronograma do Setor -->
                    <div class="bg-gray-50 rounded-lg p-6 shadow-md border border-gray-100 mt-12">
                        <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">Cronograma Geral do Setor</h2>
                        <p class="text-gray-600 mb-4 text-center">Distribuição visual das atividades ao longo do mês.</p>
                        <div class="w-full overflow-x-auto">
                            <div class="min-w-[800px] h-[400px]">
                                <canvas id="ganttChart"></canvas>
                            </div>
                        </div>
                    </div>
                </div>
            `;
            contentArea.innerHTML = htmlContent;

            // Renderiza o gráfico de barras
            const labelsBar = sortedColaboradores;
            const dataBar = sortedColaboradores.map(nome => colaboradores[nome].count);
            renderBarChart(labelsBar, dataBar);

            // Renderiza o gráfico de Gantt
            const ganttData = processosGerais.map(p => {
                const periodo = parsePeriodo(p.periodo);
                return {
                    id: p.processo_id,
                    name: p.nome_processo,
                    start: periodo.start,
                    end: periodo.end
                };
            });
            renderGanttChart(ganttData);
        };

        // Função para renderizar as demandas individuais de um colaborador
        const renderMinhasDemandasView = (colaborador) => {
            filterSection.classList.remove('hidden');
            const demandas = colaboradores[colaborador] ? colaboradores[colaborador].demandas : [];
            const processosUnicos = [...new Set(demandas.map(d => d.processo))];

            let htmlContent = `
                <div class="space-y-6">
                    <h2 class="text-2xl font-bold text-gray-800 text-center mb-6">Demandas Detalhadas de ${colaborador}</h2>
            `;

            if (demandas.length === 0) {
                htmlContent += `<p class="text-center text-gray-500">Nenhuma demanda encontrada para ${colaborador}.</p>`;
            } else {
                processosUnicos.forEach(processoId => {
                    const demandasDoProcesso = demandas.filter(d => d.processo === processoId);
                    const nomeProcesso = demandasDoProcesso[0].nome_processo;
                    htmlContent += `
                        <div class="bg-gray-50 rounded-lg p-6 shadow-md border border-gray-100">
                            <h3 class="text-xl font-bold text-gray-900 mb-4">${processoId} - ${nomeProcesso}</h3>
                            <div class="space-y-4 ml-4 border-l-2 border-gray-300 pl-4">
                    `;
                    demandasDoProcesso.forEach(demanda => {
                        htmlContent += `
                                <div class="bg-white rounded-lg p-4 shadow-sm border border-gray-200 transition-transform transform hover:scale-[1.01]">
                                    <div id="demand-${demanda.id}-display">
                                        <p class="text-gray-700 font-medium">Etapa: <span class="font-normal">${demanda.etapa}</span></p>
                                        <p class="text-sm text-gray-500 mt-1">Responsável: <span class="font-semibold text-gray-700">${demanda.colaborador}</span></p>
                                        <p class="text-sm text-gray-500 mt-1">Documentação: 
                                            <a href="${demanda.url}" target="_blank" class="text-blue-500 hover:text-blue-700 underline">${demanda.url ? 'Abrir Documento' : 'Nenhum documento'}</a>
                                        </p>
                                        <button class="mt-2 text-sm text-blue-500 hover:text-blue-700 font-semibold" onclick="editDemand(${demanda.id})">Editar</button>
                                    </div>
                                    <div id="demand-${demanda.id}-edit" class="hidden space-y-2">
                                        <label class="block text-sm font-medium text-gray-700">Etapa:</label>
                                        <input type="text" id="etapa-${demanda.id}" value="${demanda.etapa}" class="block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                        <label class="block text-sm font-medium text-gray-700">Colaborador:</label>
                                        <input type="text" id="colaborador-${demanda.id}" value="${demanda.colaborador}" class="block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                        <label class="block text-sm font-medium text-gray-700">Link da Documentação:</label>
                                        <input type="url" id="url-${demanda.id}" value="${demanda.url}" class="block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                        <button class="mt-2 text-sm text-green-500 hover:text-green-700 font-semibold" onclick="saveDemand(${demanda.id})">Salvar</button>
                                        <button class="mt-2 text-sm text-gray-500 hover:text-gray-700 font-semibold ml-2" onclick="cancelEdit(${demanda.id})">Cancelar</button>
                                    </div>
                                </div>
                        `;
                    });
                    htmlContent += `
                            </div>
                        </div>
                    `;
                });
            }
            
            htmlContent += `</div>`;
            contentArea.innerHTML = htmlContent;
        };

        window.editDemand = (id) => {
            document.getElementById(`demand-${id}-display`).classList.add('hidden');
            document.getElementById(`demand-${id}-edit`).classList.remove('hidden');
        };

        window.cancelEdit = (id) => {
            document.getElementById(`demand-${id}-display`).classList.remove('hidden');
            document.getElementById(`demand-${id}-edit`).classList.add('hidden');
        };

        window.saveDemand = (id) => {
            const etapa = document.getElementById(`etapa-${id}`).value;
            const colaborador = document.getElementById(`colaborador-${id}`).value;
            const url = document.getElementById(`url-${id}`).value;

            const demandIndex = demandasDetalhamento.findIndex(d => d.id === id);
            if (demandIndex !== -1) {
                demandasDetalhamento[demandIndex].etapa = etapa;
                demandasDetalhamento[demandIndex].colaborador = colaborador;
                demandasDetalhamento[demandIndex].url = url;
            }

            // Re-renderizar a view para refletir as mudanças
            const currentCollaborator = collaboratorSelect.value;
            renderMinhasDemandasView(currentCollaborator);
            renderGeralView(); // Atualiza os gráficos e tabelas gerais
        };
        
        // Função para renderizar o gráfico de barras
        const renderBarChart = (labels, data) => {
            const chartCanvas = document.getElementById('demandasChart');
            if (!chartCanvas) return;

            const table = document.getElementById('demandasTable');
            const tableHeight = table.offsetHeight;
            chartCanvas.style.height = `${tableHeight}px`;

            const ctx = chartCanvas.getContext('2d');
            
            // Destruir o gráfico anterior se ele existir
            if (window.myBarChart) {
                window.myBarChart.destroy();
            }

            window.myBarChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: [{
                        label: 'Número de Demandas',
                        data: data,
                        backgroundColor: [
                            'rgba(59, 130, 246, 0.6)',
                            'rgba(14, 165, 233, 0.6)',
                            'rgba(34, 197, 94, 0.6)',
                        ],
                        borderColor: [
                            'rgba(59, 130, 246, 1)',
                            'rgba(14, 165, 233, 1)',
                            'rgba(34, 197, 94, 1)',
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: 'Número de Demandas',
                            },
                            ticks: {
                                callback: function(value) {
                                    if (value % 1 === 0) {
                                        return value;
                                    }
                                }
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.dataset.label + ': ' + context.parsed.y;
                                }
                            }
                        },
                        datalabels: {
                            display: true,
                            color: '#fff',
                            formatter: (value, context) => value,
                            anchor: 'end',
                            align: 'start',
                            offset: 4,
                        }
                    },
                    animation: {
                        duration: 1500,
                        easing: 'easeInOutQuad'
                    }
                }
            });
        };

        // Função para renderizar o gráfico de Gantt
        const renderGanttChart = (ganttData) => {
            const ctx = document.getElementById('ganttChart').getContext('2d');
            
            // Mapeia os dados para o formato do gráfico de barras empilhadas
            const labels = ganttData.map(d => `${d.id} - ${d.name}`);
            const datasets = [{
                label: 'Período',
                data: ganttData.map(d => [d.start, d.end]),
                backgroundColor: [
                    'rgba(59, 130, 246, 0.7)', // P1 - Azul
                    'rgba(14, 165, 233, 0.7)', // P2 - Ciano
                    'rgba(34, 197, 94, 0.7)', // P3 - Verde
                    'rgba(234, 179, 8, 0.7)', // P4 - Amarelo
                    'rgba(249, 115, 22, 0.7)', // P5 - Laranja
                    'rgba(239, 68, 68, 0.7)', // P6 - Vermelho
                    'rgba(139, 92, 246, 0.7)', // P7 - Roxo
                    'rgba(107, 114, 128, 0.7)', // P8 - Cinza
                    'rgba(255, 99, 132, 0.7)' // P9 - Rosa
                ],
                borderColor: [
                    'rgba(59, 130, 246, 1)',
                    'rgba(14, 165, 233, 1)',
                    'rgba(34, 197, 94, 1)',
                    'rgba(234, 179, 8, 1)',
                    'rgba(249, 115, 22, 1)',
                    'rgba(239, 68, 68, 1)',
                    'rgba(139, 92, 246, 1)',
                    'rgba(107, 114, 128, 1)',
                    'rgba(255, 99, 132, 1)'
                ],
                borderWidth: 1,
                barPercentage: 0.8,
                categoryPercentage: 0.8
            }];
            
            // Destruir o gráfico anterior se ele existir
            if (window.myGanttChart) {
                window.myGanttChart.destroy();
            }

            window.myGanttChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: datasets
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            min: 0,
                            max: 30,
                            ticks: {
                                stepSize: 5,
                                callback: function(value) {
                                    return `Dia ${value}`;
                                }
                            },
                            title: {
                                display: true,
                                text: 'Período (dias)'
                            }
                        },
                        y: {
                            stacked: true,
                            grid: {
                                display: false
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    const value = context.parsed._stacks.x[0];
                                    const start = value[0];
                                    const end = value[1] > 30 ? `o dia ${value[1] - 30} do mês seguinte` : value[1];
                                    return `Dias ${start} ao ${end}`;
                                }
                            }
                        },
                        datalabels: {
                            display: false
                        }
                    }
                }
            });
        };

        // Event Listeners para os botões de navegação
        btnGeral.addEventListener('click', () => {
            renderGeralView();
            setActiveButton(btnGeral);
        });

        btnMinhasDemandas.addEventListener('click', () => {
            const selectedCollaborator = collaboratorSelect.value;
            renderMinhasDemandasView(selectedCollaborator);
            setActiveButton(btnMinhasDemandas);
        });

        collaboratorSelect.addEventListener('change', (event) => {
            renderMinhasDemandasView(event.target.value);
        });

        // Lidar com o envio do formulário para adicionar novos dados
        addDemandForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const processoId = document.getElementById('processo_id').value;
            const nomeProcesso = document.getElementById('nome_processo').value;
            const periodoDias = document.getElementById('periodo_dias').value;
            const colaboradoresStr = document.getElementById('colaboradores').value;
            
            // Gerar um ID único para a nova demanda
            const newId = Math.max(...demandasDetalhamento.map(d => d.id)) + 1;

            // Adicionar novos dados à lista de processos gerais (para o Gantt)
            processosGerais.push({
                processo_id: processoId,
                nome_processo: nomeProcesso,
                periodo: periodoDias,
                colaboradores: colaboradoresStr
            });

            // Adicionar nova demanda detalhada
            demandasDetalhamento.push({
                id: newId,
                processo: processoId,
                nome_processo: nomeProcesso,
                etapa: "nova atividade",
                colaborador: colaboradoresStr,
                url: ""
            });

            // Rerenderizar a visão geral para mostrar os novos dados
            renderGeralView();
            addDemandForm.reset(); // Limpa o formulário
        });

        // Renderiza a visão geral ao carregar a página
        window.onload = () => {
            // Atraso para garantir que a tabela seja renderizada antes de calcular a altura
            setTimeout(() => {
                renderGeralView();
                setActiveButton(btnGeral);
            }, 100);
        };
    </script>

</body>
</html>
