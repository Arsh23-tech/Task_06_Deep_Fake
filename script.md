# Task 6 Interview Script (Approximately 75–90 Seconds)

Hello, my name is Arsh Chandrakar, and this project explores how reliable large language models are when performing real-world data analysis.

For my previous research, I analyzed a Premier League player statistics dataset and evaluated Google's Gemini model. Rather than accepting the model's answers at face value, I first established my own ground truth using Python. I designed a custom metric called the **Game Changer Score**, which combines offensive and defensive performance into a single quantitative measure after normalizing multiple player statistics.

I then challenged Gemini through a series of experiments. First, I asked an open-ended question about the league's biggest game changer. Next, I provided the exact mathematical definition of my Game Changer Score and asked the model to calculate rankings using Python. Finally, I asked Gemini to act as a football coach and make strategic recommendations based on those results.

The experiments showed that prompt design had a significant impact on the quality of the analysis. When the instructions were vague, Gemini relied on its own assumptions. However, once the analytical framework was clearly defined, the model faithfully reproduced the independently computed rankings and supported its recommendations with transparent calculations.

The biggest lesson from this research is that AI can be an excellent analytical assistant, but it should not replace independent validation. Combining well-designed prompts with reproducible data analysis leads to results that are more transparent, reliable, and easier to trust. That balance between human judgment and AI assistance is what makes responsible data analysis possible.
