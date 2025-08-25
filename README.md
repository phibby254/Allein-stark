# AlleinStark
import { useState } from &#39;react&#39;;
import { ChevronRightIcon } from &#39;lucide-react&#39;; // Using Lucide React for icons. Ensure you have
&#39;lucide-react&#39; installed in your dependencies.
// Main App component which acts as the entry point and page router.
export default function App() {
// State to manage the current page view. This is a simple client-side routing solution.
const [currentPage, setCurrentPage] = useState(&#39;financial-aid&#39;);
/**
* Renders the main content based on the current page state.
* @returns {JSX.Element} The JSX for the current page.
*/
const renderPage = () =&gt; {
switch (currentPage) {
case &#39;financial-aid&#39;:
return &lt;FinancialAidNavigator /&gt;;
case &#39;childcare&#39;:
return &lt;PlaceholderPage title=&quot;Childcare Directory&quot; description=&quot;Coming soon: A
searchable directory of childcare options.&quot; /&gt;;
case &#39;local-support&#39;:
return &lt;PlaceholderPage title=&quot;Local Support Map&quot; description=&quot;Coming soon: An
interactive map to find local support services.&quot; /&gt;;
case &#39;knowledge-base&#39;:
return &lt;PlaceholderPage title=&quot;Knowledge Base&quot; description=&quot;Coming soon: Articles and
FAQs to empower single parents.&quot; /&gt;;
default:
return &lt;FinancialAidNavigator /&gt;;
}
};
return (
&lt;div className=&quot;min-h-screen bg-gray-50 font-sans antialiased text-gray-800&quot;&gt;
&lt;Header setCurrentPage={setCurrentPage} /&gt;
&lt;main className=&quot;container mx-auto px-4 py-8 md:px-6&quot;&gt;
{renderPage()}
&lt;/main&gt;
&lt;/div&gt;
);
}
// Header component with the site title and navigation links.
function Header({ setCurrentPage }) {
const navItems = [

{ id: &#39;financial-aid&#39;, name: &#39;Financial Aid&#39; },
{ id: &#39;childcare&#39;, name: &#39;Childcare&#39; },
{ id: &#39;local-support&#39;, name: &#39;Local Support&#39; },
{ id: &#39;knowledge-base&#39;, name: &#39;Knowledge Base&#39; },
];
return (
&lt;header className=&quot;bg-white shadow-md sticky top-0 z-50&quot;&gt;
&lt;div className=&quot;container mx-auto px-4 py-4 md:px-6 flex flex-col md:flex-row items-center
justify-between&quot;&gt;
{/* Logo and site title */}
&lt;div className=&quot;flex items-center space-x-2 mb-4 md:mb-0&quot;&gt;
&lt;span className=&quot;text-3xl&quot;&gt;����&lt;/span&gt;
&lt;h1 className=&quot;text-2xl md:text-3xl font-bold tracking-tight text-gray-
900&quot;&gt;AlleinStark&lt;/h1&gt;
&lt;/div&gt;
{/* Navigation links */}
&lt;nav className=&quot;flex flex-wrap justify-center md:justify-end gap-2 sm:gap-4 text-sm
md:text-base&quot;&gt;
{navItems.map(item =&gt; (
&lt;button
key={item.id}
onClick={() =&gt; setCurrentPage(item.id)}
className=&quot;py-2 px-4 rounded-full font-medium transition-colors duration-200
hover:bg-gray-100 text-gray-700 focus:outline-none focus:ring-2 focus:ring-gray-300&quot;
&gt;
{item.name}
&lt;/button&gt;
))}
&lt;/nav&gt;
&lt;/div&gt;
&lt;/header&gt;
);
}
// Main page component for the Financial Aid Navigator.
function FinancialAidNavigator() {
// State for the mock benefit check.
const [showResult, setShowResult] = useState(false);
const [isLoading, setIsLoading] = useState(false);
/**
* Handles the click event for the mock eligibility check.
* This simulates an API call or a complex calculation.

*/
const handleCheckEligibility = async () =&gt; {
setIsLoading(true);
// Simulate a network request delay.
await new Promise(resolve =&gt; setTimeout(resolve, 1500));
setShowResult(true);
setIsLoading(false);
};
return (
&lt;div className=&quot;flex flex-col items-center p-6 bg-white rounded-xl shadow-lg&quot;&gt;
&lt;h2 className=&quot;text-3xl font-semibold mb-4 text-center&quot;&gt;Financial Aid Navigator&lt;/h2&gt;
&lt;p className=&quot;text-lg text-center text-gray-600 mb-8 max-w-2xl&quot;&gt;
Navigating financial aid can be complex. Use this tool to get a simple overview of benefits
you may be entitled to as a single parent in Germany.
&lt;/p&gt;
&lt;button
onClick={handleCheckEligibility}
disabled={isLoading}
className=&quot;flex items-center justify-center space-x-2 py-3 px-8 text-lg font-bold text-white
bg-blue-600 rounded-full shadow-lg transition-transform transform hover:scale-105 active:scale-
95 disabled:bg-blue-400 disabled:cursor-not-allowed focus:outline-none focus:ring-4 focus:ring-
blue-300&quot;
&gt;
{isLoading ? (
&lt;&gt;
&lt;svg className=&quot;animate-spin h-5 w-5 text-white&quot; xmlns=&quot;http://www.w3.org/2000/svg&quot;
fill=&quot;none&quot; viewBox=&quot;0 0 24 24&quot;&gt;
&lt;circle className=&quot;opacity-25&quot; cx=&quot;12&quot; cy=&quot;12&quot; r=&quot;10&quot; stroke=&quot;currentColor&quot;
strokeWidth=&quot;4&quot;&gt;&lt;/circle&gt;
&lt;path className=&quot;opacity-75&quot; fill=&quot;currentColor&quot; d=&quot;M4 12a8 8 0 018-8V0C5.373 0 0
5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-
2.647z&quot;&gt;&lt;/path&gt;
&lt;/svg&gt;
&lt;span&gt;Checking...&lt;/span&gt;
&lt;/&gt;
) : (
&lt;&gt;
&lt;span&gt;Check My Eligibility&lt;/span&gt;
&lt;ChevronRightIcon size={24} /&gt;
&lt;/&gt;
)}
&lt;/button&gt;

{showResult &amp;&amp; (
&lt;div className=&quot;mt-12 p-6 bg-green-50 border-2 border-green-200 rounded-lg max-w-3xl
w-full animate-fadeInUp&quot;&gt;
&lt;h3 className=&quot;text-2xl font-semibold text-green-700 mb-4&quot;&gt;Initial Assessment:&lt;/h3&gt;
&lt;p className=&quot;text-green-800 leading-relaxed mb-4&quot;&gt;
Based on a simple check, you may be eligible for several key benefits. It&#39;s crucial to
follow up with the official resources as specific eligibility depends on your individual situation.
&lt;/p&gt;
&lt;ul className=&quot;space-y-4 text-lg&quot;&gt;
&lt;li className=&quot;flex items-start space-x-3 text-gray-800&quot;&gt;
&lt;ChevronRightIcon className=&quot;mt-1 text-green-600 flex-shrink-0&quot; /&gt;
&lt;div&gt;
&lt;span className=&quot;font-semibold&quot;&gt;Kindergeld:&lt;/span&gt; You are likely entitled to this
benefit for each of your children.
&lt;a href=&quot;https://www.arbeitsagentur.de/familie-und-kinder/kindergeld&quot; target=&quot;_blank&quot;
rel=&quot;noopener noreferrer&quot; className=&quot;block text-sm text-blue-600 hover:underline mt-1&quot;&gt;
Learn more and apply here
&lt;/a&gt;
&lt;/div&gt;
&lt;/li&gt;
&lt;li className=&quot;flex items-start space-x-3 text-gray-800&quot;&gt;
&lt;ChevronRightIcon className=&quot;mt-1 text-green-600 flex-shrink-0&quot; /&gt;
&lt;div&gt;
&lt;span className=&quot;font-semibold&quot;&gt;Elterngeld:&lt;/span&gt; This benefit is available to help
with income replacement after childbirth.
&lt;a href=&quot;https://familienportal.de/familienportal/familienleistungen/elterngeld&quot;
target=&quot;_blank&quot; rel=&quot;noopener noreferrer&quot; className=&quot;block text-sm text-blue-600
hover:underline mt-1&quot;&gt;
Learn more and apply here
&lt;/a&gt;
&lt;/div&gt;
&lt;/li&gt;
&lt;li className=&quot;flex items-start space-x-3 text-gray-800&quot;&gt;
&lt;ChevronRightIcon className=&quot;mt-1 text-green-600 flex-shrink-0&quot; /&gt;
&lt;div&gt;
&lt;span className=&quot;font-semibold&quot;&gt;Kinderzuschlag:&lt;/span&gt; If your income is low, this
supplement may be a great help.
&lt;a href=&quot;https://www.arbeitsagentur.de/familie-und-kinder/kinderzuschlag&quot;
target=&quot;_blank&quot; rel=&quot;noopener noreferrer&quot; className=&quot;block text-sm text-blue-600
hover:underline mt-1&quot;&gt;
Learn more and apply here
&lt;/a&gt;
&lt;/div&gt;

&lt;/li&gt;
&lt;/ul&gt;
&lt;/div&gt;
)}
&lt;/div&gt;
);
}
// A generic placeholder component for pages that are not yet built.
function PlaceholderPage({ title, description }) {
return (
&lt;div className=&quot;flex flex-col items-center justify-center p-8 bg-white rounded-xl shadow-lg
text-center&quot;&gt;
&lt;h2 className=&quot;text-3xl font-semibold text-gray-800 mb-4&quot;&gt;{title}&lt;/h2&gt;
&lt;p className=&quot;text-lg text-gray-600 max-w-prose&quot;&gt;{description}&lt;/p&gt;
&lt;div className=&quot;mt-6 text-5xl opacity-70&quot;&gt;��️&lt;/div&gt;
&lt;/div&gt;
);
}
