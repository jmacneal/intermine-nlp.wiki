My basic timeline is as follows:

Late April:
* Get more in-depth familiarity with PathQuery and how data is structured
* Talk with InterMine mentors, familiarize myself with the codebase
May 1 - May 23:
* Have a small set (10-30) of basic and moderately-complex example natural language queries (reference or use templates)
* Get in contact with community members (users?) to learn what features are most desirable, as well as general engagement with mentors and other maintainers
* Configure development environment - emacs + command line interface to local InterMine db
* Research NLP libraries/services
May 23 - June 15 (Phase 1)
* Implement basic pattern parser library (using Core.match), passing all simple test cases
* Clojure command-line interface, using library to translate natural language before passing JSON/XML to imcljs
* Add more moderate and advanced examples to test set of queries
* Maintain documentation via README files, possibly javadoc (depends on mentor preferences)
June 15 - July 13 (Phase 2)
* Extend test set even further, with a goal of > 100 example queries
* Library passes all test cases
* Port command line interface to ClojureScript, wrap in simple web interface as stand-alone single page app
* Get feedback on ease of use from mentor, others in community
* Investigate usefulness of 3rd-party libraries/services for NLP
July 13 - August 14 (Final Phase)
* If desired, incorporate NLP library
* If desired, integrate ClojureScript interface with InterMine web app
* Test edge cases, refactor
* Finalize documentation

Stretch Goals
* XML and JSON support (instead of just JSON)
* Intelligent grammar parsing using NLP
* Integration with InterMine web app
* Contextual questions (i.e., asking user for clarification when query is ambiguous)
* Automated collection and clustering of bad query results