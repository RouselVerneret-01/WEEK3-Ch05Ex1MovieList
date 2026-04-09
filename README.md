# WEEK3-Ch05Ex1MovieList

•	2.a. describing the advantages of partitioning an ASP.NET page.
Partitioning an ASP.NET page means breaking it into smaller, manageable pieces (such as user controls, partial views, components, or sections of logic). This approach offers several practical advantages:
Instead of one large, complex page, partitioning lets you work with smaller sections. This makes it easier to locate bugs, update features, and maintain the code over time.
Reusable components (like headers, footers, or forms) can be created once and used across multiple pages. For example:
•	Web Forms → User Controls (.ascx) 
•	MVC → Partial Views

Better Organization Partitioning separates concerns:
•	UI (HTML / Razor) 
•	Business logic 
•	Data access
Easy team collaboration, where you can have multiple developers can work on different parts of the same page simultaneously without conflicts. You can easily modify or replace individual sections without affecting the whole page. This is especially useful in large applications.
Partitioning helps make ASP.NET applications:
Cleaner,  Easier to manage, More reusable, Scalable
•	2.c. analyzing the process of creating and using components.
Components are reusable pieces of functionality (like classes, user controls, or services) used across an ASP.NET application. The class is compiled into the application assembly (DLL). Tracing helps track application execution for debugging.
•	4.a. describing page-level and application-level tracing.
Page-level tracing focuses on diagnostic information for a single, specific web page. When enabled, trace data is appended directly to the bottom of the rendered HTML page in the browser.
You will have :
 Activation who Enabled by adding Trace="true" to the @ Page directive at the top of an .aspx file. Best Use Case who Troubleshooting issues unique to one page, such as layout errors or specific control behavior.Key Detail where Page-level settings override application-wide tracing settings. Data Included that, Request details (time, status codes), control tree (hierarchical view of page controls), and session/application state.

•	4.b. describing the process of enabling and disabling tracing for an ASP.NET page.
To enable tracing for a specific page, follow these steps:
Modify the directive: Locate the <%@ Page ... %> directive at the top of the page's source file.
Add the Trace attribute: Set the Trace attribute to true.
o	Example: <%@ Page Trace="true" Language="C#" ... %>
o	Optional configuration: Use the TraceMode attribute to sort how messages appear.
o	SortByTime: Displays messages in the order they occurred.
o	SortByCategory: Groups messages by their user-defined categories.
Basically Tracing is disabled by default. If it has been previously enabled, you can turn it off by:
Setting the attribute to false, Change the attribute to Trace="false". Removing the attribute, simply deleting the Trace="true" part from the directive will also disable it. And some key to put on consideration, Page-level settings override application-wide settings in the Web.config. Always disable tracing before moving to a production environment, as it exposes sensitive server variables and request details to anyone viewing the page. When enabled at the page level, the trace information is automatically appended to the bottom of the rendered page in the browser.

•	4.c. describing the process of adding custom trace information to a page.
Adding custom trace information to a page involves instrumenting code to capture specific performance or functional data, typically by inserting trace, span, or span.annotate methods around key transactions. This includes defining custom messages, severity levels, or metadata tags, which are then collected and visualized in performance monitoring tools. Determine which functions, user actions, or code sections require monitoring, such as database calls or complex logic. Enhance traces by adding custom attributes (e.g., user IDs, business metrics) to tags for better filtering and context. Use tools like !OpenTelemetry, !Datadog, or !Sentry collect data and set up sampling to manage data volume.
