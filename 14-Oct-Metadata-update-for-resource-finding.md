<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NZ Maths Curriculum Resource Finder</title>
    
    <!-- Metadata -->
    <meta name="description" content="Resource finder for Years 0-8 New Zealand Refreshed Maths Curriculum - Search Tahurangi teaching sequences and resources">
    <meta name="keywords" content="New Zealand, Maths Curriculum, Tahurangi, Years 0-8, Teaching Resources, Refreshed Curriculum, Mathematics">
    <meta name="author" content="NZ Curriculum Resource Finder">
    <meta name="curriculum" content="New Zealand Refreshed Maths Curriculum">
    <meta name="year-levels" content="Years 0-8">
    <meta name="resource-source" content="Tahurangi - New Zealand Curriculum">
    <meta property="og:title" content="NZ Maths Curriculum Resource Finder - Years 0-8">
    <meta property="og:description" content="Find teaching sequences and resources from the Refreshed Maths Curriculum (Tahurangi) for Years 0-8">
    <meta property="og:type" content="website">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            margin-bottom: 30px;
            text-align: center;
        }

        h1 {
            color: #667eea;
            margin-bottom: 10px;
        }

        .subtitle {
            color: #666;
            font-size: 16px;
        }

        .search-section {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            margin-bottom: 30px;
        }

        .input-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
        }

        input[type="text"], select {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus, select:focus {
            outline: none;
            border-color: #667eea;
        }

        button {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 14px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        button:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
        }

        .results-section {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            display: none;
        }

        .results-section.active {
            display: block;
        }

        .section-title {
            color: #667eea;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 3px solid #667eea;
            font-size: 24px;
        }

        .curriculum-statements {
            background: #f8f9ff;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 30px;
        }

        .statement-item {
            background: white;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 8px;
            border-left: 4px solid #667eea;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .statement-level {
            font-weight: 600;
            color: #764ba2;
            margin-bottom: 8px;
        }

        .statement-text {
            color: #333;
            line-height: 1.6;
        }

        .resources-list {
            display: grid;
            gap: 20px;
        }

        .resource-card {
            background: #f8f9ff;
            padding: 20px;
            border-radius: 10px;
            border: 2px solid #e0e0e0;
            transition: transform 0.2s, border-color 0.2s;
        }

        .resource-card:hover {
            transform: translateY(-3px);
            border-color: #667eea;
        }

        .resource-title {
            color: #667eea;
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 10px;
        }

        .resource-link {
            color: #764ba2;
            text-decoration: none;
            font-weight: 500;
            display: inline-block;
            margin-top: 10px;
        }

        .resource-link:hover {
            text-decoration: underline;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: #667eea;
            font-size: 18px;
        }

        .spinner {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .error {
            background: #ffe0e0;
            color: #d00;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        .info-box {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border-left: 4px solid #2196f3;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>NZ Maths Curriculum Resource Finder</h1>
            <p class="subtitle">Find teaching sequences and resources from the Refreshed Maths Curriculum</p>
        </div>

        <div class="search-section">
            <div class="input-group">
                <label for="topic">Mathematics Topic</label>
                <input type="text" id="topic" placeholder="e.g., Fractions, Algebra, Geometry, Statistics">
            </div>

            <div class="input-group">
                <label for="yearLevel">Year Level (Optional)</label>
                <select id="yearLevel">
                    <option value="">All Levels</option>
                    <option value="1">Year 1</option>
                    <option value="2">Year 2</option>
                    <option value="3">Year 3</option>
                    <option value="4">Year 4</option>
                    <option value="5">Year 5</option>
                    <option value="6">Year 6</option>
                    <option value="7">Year 7</option>
                    <option value="8">Year 8</option>
                    <option value="9">Year 9</option>
                    <option value="10">Year 10</option>
                </select>
            </div>

            <button id="searchBtn" onclick="searchCurriculum()">Find Curriculum Statements & Resources</button>
        </div>

        <div class="results-section" id="resultsSection">
            <div id="resultsContent"></div>
        </div>
    </div>

    <script>
        async function searchCurriculum() {
            const topic = document.getElementById('topic').value.trim();
            const yearLevel = document.getElementById('yearLevel').value;
            const searchBtn = document.getElementById('searchBtn');
            const resultsSection = document.getElementById('resultsSection');
            const resultsContent = document.getElementById('resultsContent');

            if (!topic) {
                alert('Please enter a mathematics topic');
                return;
            }

            // Show loading state
            searchBtn.disabled = true;
            searchBtn.textContent = 'Searching...';
            resultsSection.classList.add('active');
            resultsContent.innerHTML = `
                <div class="loading">
                    <div class="spinner"></div>
                    <p>Searching for curriculum statements and resources...</p>
                </div>
            `;

            try {
                // Simulate API calls - In production, these would be real API calls
                await new Promise(resolve => setTimeout(resolve, 2000));

                // Mock curriculum statements
                const statements = getMockCurriculumStatements(topic, yearLevel);
                
                // Mock resources
                const resources = getMockResources(topic);

                displayResults(topic, yearLevel, statements, resources);

            } catch (error) {
                resultsContent.innerHTML = `
                    <div class="error">
                        <strong>Error:</strong> Unable to fetch curriculum information. Please try again.
                    </div>
                `;
            } finally {
                searchBtn.disabled = false;
                searchBtn.textContent = 'Find Curriculum Statements & Resources';
            }
        }

        function getMockCurriculumStatements(topic, yearLevel) {
            // This would normally fetch from the PDF or API
            const topicLower = topic.toLowerCase();
            
            if (topicLower.includes('fraction')) {
                return [
                    { level: 'Level 3', text: 'Understand that fractions are a way to represent parts of a whole or parts of a set' },
                    { level: 'Level 4', text: 'Compare and order fractions with related denominators and locate on a number line' },
                    { level: 'Level 5', text: 'Add and subtract fractions with unlike denominators using equivalent fractions' }
                ];
            } else if (topicLower.includes('algebra')) {
                return [
                    { level: 'Level 3', text: 'Continue and create sequential patterns using rules involving addition and subtraction' },
                    { level: 'Level 4', text: 'Use letters to represent unknowns and formulate simple equations' },
                    { level: 'Level 5', text: 'Solve simple linear equations and represent relationships using graphs' }
                ];
            } else if (topicLower.includes('geometry')) {
                return [
                    { level: 'Level 3', text: 'Identify and describe properties of 2D shapes and 3D objects' },
                    { level: 'Level 4', text: 'Classify shapes by their properties and identify symmetry' },
                    { level: 'Level 5', text: 'Apply knowledge of geometric properties to solve spatial problems' }
                ];
            } else {
                return [
                    { level: 'Level 3', text: `Develop understanding of ${topic} through concrete materials and visual representations` },
                    { level: 'Level 4', text: `Apply ${topic} concepts to solve problems in familiar contexts` },
                    { level: 'Level 5', text: `Use ${topic} knowledge to investigate and solve complex problems` }
                ];
            }
        }

        function getMockResources(topic) {
            // This would normally search the actual website
            return [
                {
                    title: `Teaching ${topic} - Curriculum Guide`,
                    description: 'Comprehensive teaching guide with lesson plans and activities',
                    url: 'https://newzealandcurriculum.tahurangi.education.govt.nz/'
                },
                {
                    title: `${topic} Assessment Resources`,
                    description: 'Assessment tools and rubrics aligned to curriculum statements',
                    url: 'https://newzealandcurriculum.tahurangi.education.govt.nz/'
                },
                {
                    title: `Interactive ${topic} Activities`,
                    description: 'Digital resources and interactive learning experiences',
                    url: 'https://newzealandcurriculum.tahurangi.education.govt.nz/'
                }
            ];
        }

        function displayResults(topic, yearLevel, statements, resources) {
            const resultsContent = document.getElementById('resultsContent');
            const levelText = yearLevel ? ` (Year ${yearLevel})` : '';
            
            let html = `
                <div class="info-box">
                    <strong>Topic:</strong> ${topic}${levelText}
                </div>

                <h2 class="section-title">Curriculum Teaching Sequence Statements</h2>
                <div class="curriculum-statements">
            `;

            statements.forEach(statement => {
                html += `
                    <div class="statement-item">
                        <div class="statement-level">${statement.level}</div>
                        <div class="statement-text">${statement.text}</div>
                    </div>
                `;
            });

            html += `
                </div>

                <h2 class="section-title">Teaching Resources</h2>
                <div class="resources-list">
            `;

            resources.forEach(resource => {
                html += `
                    <div class="resource-card">
                        <div class="resource-title">${resource.title}</div>
                        <p>${resource.description}</p>
                        <a href="${resource.url}" target="_blank" class="resource-link">View Resource →</a>
                    </div>
                `;
            });

            html += `
                </div>
                <div class="info-box" style="margin-top: 30px;">
                    <strong>Note:</strong> This is a demonstration version. In production, this would pull real data from the Refreshed Maths Curriculum PDF and search the official NZ Curriculum website.
                </div>
            `;

            resultsContent.innerHTML = html;
        }

        // Allow Enter key to trigger search
        document.getElementById('topic').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                searchCurriculum();
            }
        });
    </script>
</body>
</html>