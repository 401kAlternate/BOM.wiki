library(shiny)

# Define some sample web pages stored as HTML content
pages <- list(
    "Blue Ocean Navigator" = "<h1>Blue Ocean Navigator</h1>
    <h2>Market Analysis</h2><p>Problem: What confusion or resistance do I have regarding finding the right market for my guidance?</p>
    <h2>Strategic Objective</h2><p>Solution: Clear the path for understanding the ideal market, knowing what’s missing and who needs it.</p>
    <h2>Action Plan</h2><p>The starving crowd in this role is a group seeking strategic direction or guidance. You need to connect with them emotionally and identify their urgent need for navigational help.</p>
	
<h2>Starving Crowd</h2><p>Who are they? Businesses struggling with decision-making, lacking clear direction, or feeling overwhelmed by competition.
<ol>
Where to find them? <br>
LinkedIn business groups <br>
CEO roundtables <br>
Business coaching forums <br>
Strategy & growth conferences </ol><br></p> 

<h2>How to Trigger Their Hunger?</h2><p>
<ol>
Use case studies of failed businesses that lacked navigation.<br>
Highlight the cost of inaction (lost revenue, market position). <br>
Offer quick-win frameworks to hook them in.<br>
</ol>

</p>",
	
		"Blue Ocean Explorer" = "<h1>Blue Ocean Explorer</h1>
    <h2>Demographics</h2><p>Problem: Do I have any fears or doubts about exploring new markets or niches?</p>
    <h2>Market Trends</h2><p>Solution: Understand the risks and potential in exploring new, untapped markets.</p>
    <h2>Competitor Analysis</h2><p>The starving crowd here would be individuals or businesses looking for unexplored opportunities. Your message needs to tap into their desire for new solutions and possibilities. 
	
	<h2>Starving Crowd</h2><p>Who are they? Business leaders and innovators looking for the next big thing but struggling to find it.
<ol>
Where to find them? <br>
Startup incubators <br>
VC-backed founder communities <br>
Futurist and tech trend conferences </ol><br></p> 

<h2>How to Trigger Their Hunger?</h2><p>
<ol>
Show missed opportunities due to lack of insight.<br>
Use FOMO (fear of missing out) on emerging markets. <br>
Offer proprietary research on high-growth industries.<br>
</ol>
	
	
	
	
	
	</p>",
	
			"Blue Ocean Trailblazer" = "<h1>Blue Ocean Trailblazer</h1>
    <h2>Idea Generation</h2><p>Problem: Am I worried about being the first to target this new market?</p>
    <h2>Development Stage</h2><p>Solution: Focus on creating a new wave of demand through breakthrough ideas.</p>
    <h2>Resource Allocation</h2><p>The starving crowd here would be individuals or businesses looking for unexplored opportunities. Your message needs to tap into their desire for new solutions and possibilities. </p>",
	
	"Blue Ocean Strategist" = "<h1>Blue Ocean Strategist </h1>
    <h2>SWOT Analysis</h2><p>Problem: What fears do I have about positioning my strategy to the right crowd?</p>
    <h2>Value Proposition</h2><p>Solution: Define the strategic roadmap that meets the needs of your specific target market.</p>
    <h2>Competitive Landscape</h2><p>The starving crowd here wants clear, actionable strategies that solve a specific, urgent problem. They are tired of uncertainty and seek reliable guidance. </p>",
	
	"Blue Ocean Cost Cutter" = "<h1>Blue Ocean Cost Cutter </h1>
    <h2>Cost Breakdown</h2><p>Problem: Am I afraid that my audience may not respond to a cost-saving solution?</p>
    <h2>Cost Reduction Strategies</h2><p>Solution: Show them how your solution can save them money without sacrificing quality or results.</p>
    <h2>ROI Analysis</h2><p>The starving crowd is an audience struggling with budget constraints. They are eager for a cost-effective way to achieve their goals, and your solution should emphasize value and savings.</p>",
	
	"Blue Ocean Customer Advocate" = "<h1>Blue Ocean Customer Advocate </h1>
    <h2>Customer Surveys</h2><p>Problem: Do I have any biases or judgments that limit my understanding of the customer’s needs?</p>
    <h2>Feedback Analysis</h2><p>Solution: Build customer-centric solutions that directly respond to their pain points.</p>
    <h2>Customer Segmentation</h2><p>The starving crowd for this role is a group seeking solutions that prioritize their needs. They are frustrated with generic products that don't resonate. Your communication should center around understanding and empathy for their needs.</p>",
	
	"Blue Ocean Evangelist" = "<h1>Blue Ocean Cost Cutter </h1>
    <h2>Messaging Strategy</h2><p>Problem: Am I hesitant to advocate for bold new ideas that may seem unconventional or risky to others?</p>
    <h2>Audience Segmentation</h2><p>Solution: Champion and advocate for innovation, positioning the business as a leader in creative, forward-thinking solutions.</p>
    <h2>Channels</h2><p>The starving crowd for this role is composed of audiences who are excited by innovation. They are looking for fresh, bold ideas and solutions that challenge the status quo, offering new possibilities and groundbreaking approaches. </p>",
	
		"Blue Ocean Negotiator" = "<h1>Blue Ocean Negotiator </h1>
    <h2>Terms & Conditions</h2><p>Problem: Do I fear that negotiating with my market or clients will be challenging or unproductive?</p>
    <h2>Legal Considerations</h2><p>Solution: Focus on value-based negotiation that benefits both parties, creating a win-win scenario.</p>
    <h2>Negotiation Points</h2><p>The starving crowd here would be those looking for fair, value-driven agreements. They want a solution that speaks to their best interests while ensuring mutual benefit. </p>",
	
	"Blue Ocean Adapter" = "<h1>Blue Ocean Adapter </h1>
    <h2>Market Changes</h2><p>Problem: Do I fear that my ability to adapt will be too slow or ineffective, or worse, that my organization will be left behind in a changing market?</p>
    <h2>Customer Feedback</h2><p>Solution: Develop agile frameworks, responsive strategies, and dynamic processes that allow businesses to pivot quickly and effectively in evolving markets.</p>
    <h2>Adaptation Strategies</h2><p>The starving crowd consists of businesses struggling to keep up with rapid industry shifts, technological advancements, or consumer trends. They need a Blue Ocean Adapter who can help them embrace agility, innovate continuously, and stay ahead of the competition.</p>"

	
	
)

# UI
ui <- fluidPage(
  titlePanel("Mini Internet Emulator"),
  sidebarLayout(
    sidebarPanel(
      selectInput("page", "Choose a Page:", choices = names(pages))
    ),
    mainPanel(
      htmlOutput("content")
    )
  )
)

# Server
server <- function(input, output) {
  output$content <- renderUI({
    HTML(pages[[input$page]])
  })
}

# Run App
shinyApp(ui, server)

