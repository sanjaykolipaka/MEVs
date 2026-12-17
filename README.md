# MEVs
MEV Selection Engine for IFRS 9/ECL AI Agent - Developer Design Document 

Comprehensive guide for developers to build an AI agent that selects macroeconomic variables using correlation, lag analysis, scoring and ranking. 

Objective 

Identify and rank MEVs for credit risk and ECL modelling. 

Required Inputs 

Loan level data, default status, portfolio default rate and macroeconomic variables. 

Sample Dataset 

Year 

Default Rate 

GDP 

Unemployment 

2015 

0.50 

8.0 

4.5 

2016 

0.70 

7.8 

4.8 

2017 

0.90 

7.5 

5.0 

2018 

1.20 

7.2 

5.2 

2019 

1.40 

6.8 

5.5 

Correlation Calculation Example 

Mean GDP = 6.61, Mean Default Rate = 1.37 

Year 

GDP 

DR 

GDP-Mean 

DR-Mean 

Product 

2015 

8.0 

0.50 

1.39 

-0.87 

-1.209 

2016 

7.8 

0.70 

1.19 

-0.67 

-0.797 

GDP-Mean = GDP - Average GDP. DR-Mean = Default Rate - Average Default Rate. Product = (GDP-Mean)*(DR-Mean). 

Pearson Correlation = Sum(Product) / sqrt(Sum(GDP-Mean^2) * Sum(DR-Mean^2)) 

Example correlation result: -0.903 

Correlation Interpretation 

-0.903 indicates a very strong negative relationship. GDP up means defaults tend to move down. 

Scoring Process 

Score = ABS(Correlation) * 100 

Variable 

Correlation 

Score 

GDP 

-0.903 

90.3 

Unemployment 

0.944 

94.4 

Inflation 

0.63 

63.0 

Lag Analysis 

Test current and lagged MEVs and choose the highest absolute correlation. 

Final Ranking Formula 

Final Score = 50% Correlation Score + 30% Stability Score + 20% Data Quality Score 

AI Agent Workflow 

Data Ingestion -> Data Quality Checks -> Correlation Engine -> Lag Engine -> Ranking Engine -> Selected MEVs -> TTC to PIT Modelling -> Overlay Recommendation -> ECL Impact -> Narrative Generator 



Folder Structure

\.venv
\backend
\data
\docs
\frontend
\outputs
\prompts
\reports
\scripts
\.venv\Include
\.venv\Lib
\.venv\Scripts
\.venv\Lib\site-packages
\.venv\Lib\site-packages\annotated_doc
\.venv\Lib\site-packages\annotated_doc-0.0.7.dist-info
\.venv\Lib\site-packages\annotated_types
\.venv\Lib\site-packages\annotated_types-0.8.0.dist-info
\.venv\Lib\site-packages\anyio
\.venv\Lib\site-packages\anyio-4.16.0.dist-info
\.venv\Lib\site-packages\click
\.venv\Lib\site-packages\click-8.5.1.dist-info
\.venv\Lib\site-packages\cloudpickle
\.venv\Lib\site-packages\cloudpickle-3.1.3.dist-info
\.venv\Lib\site-packages\colorama
\.venv\Lib\site-packages\colorama-0.4.6.dist-info
\.venv\Lib\site-packages\dateutil
\.venv\Lib\site-packages\docx
\.venv\Lib\site-packages\dotenv
\.venv\Lib\site-packages\et_xmlfile
\.venv\Lib\site-packages\et_xmlfile-2.0.0.dist-info
\.venv\Lib\site-packages\fastapi
\.venv\Lib\site-packages\fastapi-0.166.0.dist-info
\.venv\Lib\site-packages\formulaic
\.venv\Lib\site-packages\formulaic-1.2.2.dist-info
\.venv\Lib\site-packages\h11
\.venv\Lib\site-packages\h11-0.16.0.dist-info
\.venv\Lib\site-packages\idna
\.venv\Lib\site-packages\idna-3.21.dist-info
\.venv\Lib\site-packages\interface_meta
\.venv\Lib\site-packages\interface_meta-2.0.1.dist-info
\.venv\Lib\site-packages\joblib
\.venv\Lib\site-packages\joblib-1.6.0.dist-info
\.venv\Lib\site-packages\loguru
\.venv\Lib\site-packages\loguru-0.8.0.dist-info
\.venv\Lib\site-packages\lxml
\.venv\Lib\site-packages\lxml-6.2.1.dist-info
\.venv\Lib\site-packages\multipart
\.venv\Lib\site-packages\narwhals
\.venv\Lib\site-packages\narwhals-2.31.0.dist-info
\.venv\Lib\site-packages\numpy
\.venv\Lib\site-packages\numpy-2.5.5.dist-info
\.venv\Lib\site-packages\numpy.libs
\.venv\Lib\site-packages\openpyxl
\.venv\Lib\site-packages\openpyxl-3.1.5.dist-info
\.venv\Lib\site-packages\opentelemetry
\.venv\Lib\site-packages\opentelemetry_api-1.46.1.dist-info
\.venv\Lib\site-packages\packaging
\.venv\Lib\site-packages\packaging-26.4.dist-info
\.venv\Lib\site-packages\pandas
\.venv\Lib\site-packages\pandas-3.1.2.dist-info
\.venv\Lib\site-packages\pandas.libs
\.venv\Lib\site-packages\patsy
\.venv\Lib\site-packages\patsy-1.0.3.dist-info
\.venv\Lib\site-packages\pip
\.venv\Lib\site-packages\pip-25.0.1.dist-info
\.venv\Lib\site-packages\pydantic
\.venv\Lib\site-packages\pydantic-2.14.4.dist-info
\.venv\Lib\site-packages\pydantic_core
\.venv\Lib\site-packages\pydantic_core-2.50.5.dist-info
\.venv\Lib\site-packages\python_dateutil-4.0.0.dist-info
\.venv\Lib\site-packages\python_docx-1.2.0.dist-info
\.venv\Lib\site-packages\python_dotenv-1.2.4.dist-info
\.venv\Lib\site-packages\python_multipart
\.venv\Lib\site-packages\python_multipart-0.0.34.dist-info
\.venv\Lib\site-packages\scikit_learn-1.9.1.dist-info
\.venv\Lib\site-packages\scipy
\.venv\Lib\site-packages\scipy-1.18.1.dist-info
\.venv\Lib\site-packages\scipy.libs
\.venv\Lib\site-packages\sklearn
\.venv\Lib\site-packages\starlette
\.venv\Lib\site-packages\starlette-1.10.0.dist-info
\.venv\Lib\site-packages\statsmodels
\.venv\Lib\site-packages\statsmodels-0.15.0.dist-info
\.venv\Lib\site-packages\threadpoolctl-3.8.0.dist-info
\.venv\Lib\site-packages\typing_extensions-4.16.0.dist-info
\.venv\Lib\site-packages\typing_inspection
\.venv\Lib\site-packages\typing_inspection-0.4.5.dist-info
\.venv\Lib\site-packages\tzdata
\.venv\Lib\site-packages\tzdata-2026.6.dist-info
\.venv\Lib\site-packages\uvicorn
\.venv\Lib\site-packages\uvicorn-0.56.0.dist-info
\.venv\Lib\site-packages\win32_setctime
\.venv\Lib\site-packages\win32_setctime-1.2.1.dist-info
\.venv\Lib\site-packages\wrapt
\.venv\Lib\site-packages\wrapt-2.5.2.dist-info
\.venv\Lib\site-packages\wrapt-stubs
\.venv\Lib\site-packages\xlsxwriter
\.venv\Lib\site-packages\xlsxwriter-3.3.5.dist-info
\.venv\Lib\site-packages\__pycache__
\.venv\Lib\site-packages\annotated_doc\__pycache__
\.venv\Lib\site-packages\annotated_doc-0.0.7.dist-info\licenses
\.venv\Lib\site-packages\annotated_types\__pycache__
\.venv\Lib\site-packages\annotated_types-0.8.0.dist-info\licenses
\.venv\Lib\site-packages\anyio\abc
\.venv\Lib\site-packages\anyio\streams
\.venv\Lib\site-packages\anyio\_backends
\.venv\Lib\site-packages\anyio\_core
\.venv\Lib\site-packages\anyio\__pycache__
\.venv\Lib\site-packages\anyio\abc\__pycache__
\.venv\Lib\site-packages\anyio\streams\__pycache__
\.venv\Lib\site-packages\anyio\_backends\__pycache__
\.venv\Lib\site-packages\anyio\_core\__pycache__
\.venv\Lib\site-packages\anyio-4.16.0.dist-info\licenses
\.venv\Lib\site-packages\click\__pycache__
\.venv\Lib\site-packages\click-8.5.1.dist-info\licenses
\.venv\Lib\site-packages\cloudpickle\__pycache__
\.venv\Lib\site-packages\cloudpickle-3.1.3.dist-info\licenses
\.venv\Lib\site-packages\colorama\tests
\.venv\Lib\site-packages\colorama\__pycache__
\.venv\Lib\site-packages\colorama\tests\__pycache__
\.venv\Lib\site-packages\colorama-0.4.6.dist-info\licenses
\.venv\Lib\site-packages\dateutil\parser
\.venv\Lib\site-packages\dateutil\tz
\.venv\Lib\site-packages\dateutil\zoneinfo
\.venv\Lib\site-packages\dateutil\__pycache__
\.venv\Lib\site-packages\dateutil\parser\__pycache__
\.venv\Lib\site-packages\dateutil\tz\__pycache__
\.venv\Lib\site-packages\dateutil\zoneinfo\__pycache__
\.venv\Lib\site-packages\docx\dml
\.venv\Lib\site-packages\docx\drawing
\.venv\Lib\site-packages\docx\enum
\.venv\Lib\site-packages\docx\image
\.venv\Lib\site-packages\docx\opc
\.venv\Lib\site-packages\docx\oxml
\.venv\Lib\site-packages\docx\parts
\.venv\Lib\site-packages\docx\styles
\.venv\Lib\site-packages\docx\templates
\.venv\Lib\site-packages\docx\text
\.venv\Lib\site-packages\docx\__pycache__
\.venv\Lib\site-packages\docx\dml\__pycache__
\.venv\Lib\site-packages\docx\drawing\__pycache__
\.venv\Lib\site-packages\docx\enum\__pycache__
\.venv\Lib\site-packages\docx\image\__pycache__
\.venv\Lib\site-packages\docx\opc\parts
\.venv\Lib\site-packages\docx\opc\__pycache__
\.venv\Lib\site-packages\docx\opc\parts\__pycache__
\.venv\Lib\site-packages\docx\oxml\text
\.venv\Lib\site-packages\docx\oxml\__pycache__
\.venv\Lib\site-packages\docx\oxml\text\__pycache__
\.venv\Lib\site-packages\docx\parts\__pycache__
\.venv\Lib\site-packages\docx\styles\__pycache__
\.venv\Lib\site-packages\docx\templates\default-docx-template
\.venv\Lib\site-packages\docx\templates\default-docx-template\customXml
\.venv\Lib\site-packages\docx\templates\default-docx-template\docProps
\.venv\Lib\site-packages\docx\templates\default-docx-template\word
\.venv\Lib\site-packages\docx\templates\default-docx-template\_rels
\.venv\Lib\site-packages\docx\templates\default-docx-template\customXml\_rels
\.venv\Lib\site-packages\docx\templates\default-docx-template\word\theme
\.venv\Lib\site-packages\docx\templates\default-docx-template\word\_rels
\.venv\Lib\site-packages\docx\text\__pycache__
\.venv\Lib\site-packages\dotenv\__pycache__
\.venv\Lib\site-packages\et_xmlfile\__pycache__
\.venv\Lib\site-packages\fastapi\.agents
\.venv\Lib\site-packages\fastapi\dependencies
\.venv\Lib\site-packages\fastapi\middleware
\.venv\Lib\site-packages\fastapi\openapi
\.venv\Lib\site-packages\fastapi\security
\.venv\Lib\site-packages\fastapi\telemetry
\.venv\Lib\site-packages\fastapi\_compat
\.venv\Lib\site-packages\fastapi\__pycache__
\.venv\Lib\site-packages\fastapi\.agents\skills
\.venv\Lib\site-packages\fastapi\.agents\skills\fastapi
\.venv\Lib\site-packages\fastapi\.agents\skills\fastapi\references
\.venv\Lib\site-packages\fastapi\dependencies\__pycache__
\.venv\Lib\site-packages\fastapi\middleware\__pycache__
\.venv\Lib\site-packages\fastapi\openapi\__pycache__
\.venv\Lib\site-packages\fastapi\security\__pycache__
\.venv\Lib\site-packages\fastapi\telemetry\__pycache__
\.venv\Lib\site-packages\fastapi\_compat\__pycache__
\.venv\Lib\site-packages\fastapi-0.166.0.dist-info\licenses
\.venv\Lib\site-packages\formulaic\materializers
\.venv\Lib\site-packages\formulaic\parser
\.venv\Lib\site-packages\formulaic\transforms
\.venv\Lib\site-packages\formulaic\utils
\.venv\Lib\site-packages\formulaic\__pycache__
\.venv\Lib\site-packages\formulaic\materializers\types
\.venv\Lib\site-packages\formulaic\materializers\__pycache__
\.venv\Lib\site-packages\formulaic\materializers\types\__pycache__
\.venv\Lib\site-packages\formulaic\parser\algos
\.venv\Lib\site-packages\formulaic\parser\types
\.venv\Lib\site-packages\formulaic\parser\__pycache__
\.venv\Lib\site-packages\formulaic\parser\algos\__pycache__
\.venv\Lib\site-packages\formulaic\parser\types\__pycache__
\.venv\Lib\site-packages\formulaic\transforms\__pycache__
\.venv\Lib\site-packages\formulaic\utils\__pycache__
\.venv\Lib\site-packages\formulaic-1.2.2.dist-info\licenses
\.venv\Lib\site-packages\h11\__pycache__
\.venv\Lib\site-packages\h11-0.16.0.dist-info\licenses
\.venv\Lib\site-packages\idna\__pycache__
\.venv\Lib\site-packages\idna-3.21.dist-info\licenses
\.venv\Lib\site-packages\interface_meta\utils
\.venv\Lib\site-packages\interface_meta\__pycache__
\.venv\Lib\site-packages\interface_meta\utils\__pycache__
\.venv\Lib\site-packages\interface_meta-2.0.1.dist-info\licenses
\.venv\Lib\site-packages\joblib\externals
\.venv\Lib\site-packages\joblib\test
\.venv\Lib\site-packages\joblib\__pycache__
\.venv\Lib\site-packages\joblib\externals\loky
\.venv\Lib\site-packages\joblib\externals\__pycache__
\.venv\Lib\site-packages\joblib\externals\loky\backend
\.venv\Lib\site-packages\joblib\externals\loky\__pycache__
\.venv\Lib\site-packages\joblib\externals\loky\backend\__pycache__
\.venv\Lib\site-packages\joblib\test\data
\.venv\Lib\site-packages\joblib\test\__pycache__
\.venv\Lib\site-packages\joblib\test\data\__pycache__
\.venv\Lib\site-packages\joblib-1.6.0.dist-info\licenses
\.venv\Lib\site-packages\loguru\__pycache__
\.venv\Lib\site-packages\loguru-0.8.0.dist-info\licenses
\.venv\Lib\site-packages\lxml\html
\.venv\Lib\site-packages\lxml\includes
\.venv\Lib\site-packages\lxml\isoschematron
\.venv\Lib\site-packages\lxml\__pycache__
\.venv\Lib\site-packages\lxml\html\__pycache__
\.venv\Lib\site-packages\lxml\includes\extlibs
\.venv\Lib\site-packages\lxml\includes\libexslt
\.venv\Lib\site-packages\lxml\includes\libxml
\.venv\Lib\site-packages\lxml\includes\libxslt
\.venv\Lib\site-packages\lxml\includes\__pycache__
\.venv\Lib\site-packages\lxml\includes\extlibs\__pycache__
\.venv\Lib\site-packages\lxml\includes\libexslt\__pycache__
\.venv\Lib\site-packages\lxml\includes\libxml\__pycache__
\.venv\Lib\site-packages\lxml\includes\libxslt\__pycache__
\.venv\Lib\site-packages\lxml\isoschematron\resources
\.venv\Lib\site-packages\lxml\isoschematron\__pycache__
\.venv\Lib\site-packages\lxml\isoschematron\resources\rng
\.venv\Lib\site-packages\lxml\isoschematron\resources\xsl
\.venv\Lib\site-packages\lxml\isoschematron\resources\xsl\iso-schematron-xslt1
\.venv\Lib\site-packages\lxml-6.2.1.dist-info\licenses
\.venv\Lib\site-packages\multipart\__pycache__
\.venv\Lib\site-packages\narwhals\stable
\.venv\Lib\site-packages\narwhals\testing
\.venv\Lib\site-packages\narwhals\_arrow
\.venv\Lib\site-packages\narwhals\_compliant
\.venv\Lib\site-packages\narwhals\_dask
\.venv\Lib\site-packages\narwhals\_duckdb
\.venv\Lib\site-packages\narwhals\_ibis
\.venv\Lib\site-packages\narwhals\_interchange
\.venv\Lib\site-packages\narwhals\_pandas_like
\.venv\Lib\site-packages\narwhals\_polars
\.venv\Lib\site-packages\narwhals\_spark_like
\.venv\Lib\site-packages\narwhals\_sql
\.venv\Lib\site-packages\narwhals\__pycache__
\.venv\Lib\site-packages\narwhals\stable\v1
\.venv\Lib\site-packages\narwhals\stable\v2
\.venv\Lib\site-packages\narwhals\stable\__pycache__
\.venv\Lib\site-packages\narwhals\stable\v1\__pycache__
\.venv\Lib\site-packages\narwhals\stable\v2\__pycache__
\.venv\Lib\site-packages\narwhals\testing\asserts
\.venv\Lib\site-packages\narwhals\testing\__pycache__
\.venv\Lib\site-packages\narwhals\testing\asserts\__pycache__
\.venv\Lib\site-packages\narwhals\_arrow\__pycache__
\.venv\Lib\site-packages\narwhals\_compliant\__pycache__
\.venv\Lib\site-packages\narwhals\_dask\__pycache__
\.venv\Lib\site-packages\narwhals\_duckdb\__pycache__
\.venv\Lib\site-packages\narwhals\_ibis\__pycache__
\.venv\Lib\site-packages\narwhals\_interchange\__pycache__
\.venv\Lib\site-packages\narwhals\_pandas_like\__pycache__
\.venv\Lib\site-packages\narwhals\_polars\__pycache__
\.venv\Lib\site-packages\narwhals\_spark_like\__pycache__
\.venv\Lib\site-packages\narwhals\_sql\__pycache__
\.venv\Lib\site-packages\narwhals-2.31.0.dist-info\licenses
\.venv\Lib\site-packages\numpy\char
\.venv\Lib\site-packages\numpy\core
\.venv\Lib\site-packages\numpy\ctypeslib
\.venv\Lib\site-packages\numpy\doc
\.venv\Lib\site-packages\numpy\f2py
\.venv\Lib\site-packages\numpy\fft
\.venv\Lib\site-packages\numpy\lib
\.venv\Lib\site-packages\numpy\linalg
\.venv\Lib\site-packages\numpy\ma
\.venv\Lib\site-packages\numpy\matrixlib
\.venv\Lib\site-packages\numpy\polynomial
\.venv\Lib\site-packages\numpy\random
\.venv\Lib\site-packages\numpy\rec
\.venv\Lib\site-packages\numpy\strings
\.venv\Lib\site-packages\numpy\testing
\.venv\Lib\site-packages\numpy\tests
\.venv\Lib\site-packages\numpy\typing
\.venv\Lib\site-packages\numpy\_core
\.venv\Lib\site-packages\numpy\_pyinstaller
\.venv\Lib\site-packages\numpy\_typing
\.venv\Lib\site-packages\numpy\_utils
\.venv\Lib\site-packages\numpy\__pycache__
\.venv\Lib\site-packages\numpy\char\__pycache__
\.venv\Lib\site-packages\numpy\core\__pycache__
\.venv\Lib\site-packages\numpy\ctypeslib\__pycache__
\.venv\Lib\site-packages\numpy\doc\__pycache__
\.venv\Lib\site-packages\numpy\f2py\src
\.venv\Lib\site-packages\numpy\f2py\tests
\.venv\Lib\site-packages\numpy\f2py\_backends
\.venv\Lib\site-packages\numpy\f2py\__pycache__
\.venv\Lib\site-packages\numpy\f2py\tests\src
\.venv\Lib\site-packages\numpy\f2py\tests\__pycache__
\.venv\Lib\site-packages\numpy\f2py\tests\src\abstract_interface
\.venv\Lib\site-packages\numpy\f2py\tests\src\array_from_pyobj
\.venv\Lib\site-packages\numpy\f2py\tests\src\assumed_shape
\.venv\Lib\site-packages\numpy\f2py\tests\src\block_docstring
\.venv\Lib\site-packages\numpy\f2py\tests\src\callback
\.venv\Lib\site-packages\numpy\f2py\tests\src\cli
\.venv\Lib\site-packages\numpy\f2py\tests\src\common
\.venv\Lib\site-packages\numpy\f2py\tests\src\crackfortran
\.venv\Lib\site-packages\numpy\f2py\tests\src\f2cmap
\.venv\Lib\site-packages\numpy\f2py\tests\src\inplace
\.venv\Lib\site-packages\numpy\f2py\tests\src\isocintrin
\.venv\Lib\site-packages\numpy\f2py\tests\src\kind
\.venv\Lib\site-packages\numpy\f2py\tests\src\mixed
\.venv\Lib\site-packages\numpy\f2py\tests\src\modules
\.venv\Lib\site-packages\numpy\f2py\tests\src\negative_bounds
\.venv\Lib\site-packages\numpy\f2py\tests\src\parameter
\.venv\Lib\site-packages\numpy\f2py\tests\src\quoted_character
\.venv\Lib\site-packages\numpy\f2py\tests\src\regression
\.venv\Lib\site-packages\numpy\f2py\tests\src\return_character
\.venv\Lib\site-packages\numpy\f2py\tests\src\return_complex
\.venv\Lib\site-packages\numpy\f2py\tests\src\return_integer
\.venv\Lib\site-packages\numpy\f2py\tests\src\return_logical
\.venv\Lib\site-packages\numpy\f2py\tests\src\return_real
\.venv\Lib\site-packages\numpy\f2py\tests\src\routines
\.venv\Lib\site-packages\numpy\f2py\tests\src\size
\.venv\Lib\site-packages\numpy\f2py\tests\src\string
\.venv\Lib\site-packages\numpy\f2py\tests\src\value_attrspec
\.venv\Lib\site-packages\numpy\f2py\tests\src\modules\gh25337
\.venv\Lib\site-packages\numpy\f2py\tests\src\modules\gh26920
\.venv\Lib\site-packages\numpy\f2py\_backends\__pycache__
\.venv\Lib\site-packages\numpy\fft\tests
\.venv\Lib\site-packages\numpy\fft\__pycache__
\.venv\Lib\site-packages\numpy\fft\tests\__pycache__
\.venv\Lib\site-packages\numpy\lib\tests
\.venv\Lib\site-packages\numpy\lib\__pycache__
\.venv\Lib\site-packages\numpy\lib\tests\data
\.venv\Lib\site-packages\numpy\lib\tests\__pycache__
\.venv\Lib\site-packages\numpy\linalg\tests
\.venv\Lib\site-packages\numpy\linalg\__pycache__
\.venv\Lib\site-packages\numpy\linalg\tests\__pycache__
\.venv\Lib\site-packages\numpy\ma\tests
\.venv\Lib\site-packages\numpy\ma\__pycache__
\.venv\Lib\site-packages\numpy\ma\tests\__pycache__
\.venv\Lib\site-packages\numpy\matrixlib\tests
\.venv\Lib\site-packages\numpy\matrixlib\__pycache__
\.venv\Lib\site-packages\numpy\matrixlib\tests\__pycache__
\.venv\Lib\site-packages\numpy\polynomial\tests
\.venv\Lib\site-packages\numpy\polynomial\__pycache__
\.venv\Lib\site-packages\numpy\polynomial\tests\__pycache__
\.venv\Lib\site-packages\numpy\random\lib
\.venv\Lib\site-packages\numpy\random\tests
\.venv\Lib\site-packages\numpy\random\_examples
\.venv\Lib\site-packages\numpy\random\__pycache__
\.venv\Lib\site-packages\numpy\random\tests\data
\.venv\Lib\site-packages\numpy\random\tests\__pycache__
\.venv\Lib\site-packages\numpy\random\tests\data\__pycache__
\.venv\Lib\site-packages\numpy\random\_examples\cffi
\.venv\Lib\site-packages\numpy\random\_examples\cython
\.venv\Lib\site-packages\numpy\random\_examples\numba
\.venv\Lib\site-packages\numpy\random\_examples\cffi\__pycache__
\.venv\Lib\site-packages\numpy\random\_examples\numba\__pycache__
\.venv\Lib\site-packages\numpy\rec\__pycache__
\.venv\Lib\site-packages\numpy\strings\__pycache__
\.venv\Lib\site-packages\numpy\testing\tests
\.venv\Lib\site-packages\numpy\testing\_private
\.venv\Lib\site-packages\numpy\testing\__pycache__
\.venv\Lib\site-packages\numpy\testing\tests\__pycache__
\.venv\Lib\site-packages\numpy\testing\_private\__pycache__
\.venv\Lib\site-packages\numpy\tests\__pycache__
\.venv\Lib\site-packages\numpy\typing\tests
\.venv\Lib\site-packages\numpy\typing\__pycache__
\.venv\Lib\site-packages\numpy\typing\tests\data
\.venv\Lib\site-packages\numpy\typing\tests\__pycache__
\.venv\Lib\site-packages\numpy\typing\tests\data\fail
\.venv\Lib\site-packages\numpy\typing\tests\data\misc
\.venv\Lib\site-packages\numpy\typing\tests\data\pass
\.venv\Lib\site-packages\numpy\typing\tests\data\reveal
\.venv\Lib\site-packages\numpy\typing\tests\data\pass\__pycache__
\.venv\Lib\site-packages\numpy\_core\include
\.venv\Lib\site-packages\numpy\_core\lib
\.venv\Lib\site-packages\numpy\_core\tests
\.venv\Lib\site-packages\numpy\_core\__pycache__
\.venv\Lib\site-packages\numpy\_core\include\numpy
\.venv\Lib\site-packages\numpy\_core\include\numpy\random
\.venv\Lib\site-packages\numpy\_core\lib\pkgconfig
\.venv\Lib\site-packages\numpy\_core\tests\data
\.venv\Lib\site-packages\numpy\_core\tests\examples
\.venv\Lib\site-packages\numpy\_core\tests\__pycache__
\.venv\Lib\site-packages\numpy\_core\tests\examples\cython
\.venv\Lib\site-packages\numpy\_core\tests\examples\limited_api
\.venv\Lib\site-packages\numpy\_core\tests\examples\cython\__pycache__
\.venv\Lib\site-packages\numpy\_core\tests\examples\limited_api\__pycache__
\.venv\Lib\site-packages\numpy\_pyinstaller\tests
\.venv\Lib\site-packages\numpy\_pyinstaller\__pycache__
\.venv\Lib\site-packages\numpy\_pyinstaller\tests\__pycache__
\.venv\Lib\site-packages\numpy\_typing\__pycache__
\.venv\Lib\site-packages\numpy\_utils\__pycache__
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\fft
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\linalg
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\ma
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\fft\pocketfft
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\linalg\lapack_lite
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\distributions
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\mt19937
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\pcg64
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\philox
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\sfc64
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\random\src\splitmix64
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\include
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\include\numpy
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\include\numpy\libdivide
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\common
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\highway
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\multiarray
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\npysort
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\umath
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\common\pythoncapi-compat
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\npysort\x86-simd-sort
\.venv\Lib\site-packages\numpy-2.5.5.dist-info\licenses\numpy\_core\src\umath\svml
\.venv\Lib\site-packages\openpyxl\cell
\.venv\Lib\site-packages\openpyxl\chart
\.venv\Lib\site-packages\openpyxl\chartsheet
\.venv\Lib\site-packages\openpyxl\comments
\.venv\Lib\site-packages\openpyxl\compat
\.venv\Lib\site-packages\openpyxl\descriptors
\.venv\Lib\site-packages\openpyxl\drawing
\.venv\Lib\site-packages\openpyxl\formatting
\.venv\Lib\site-packages\openpyxl\formula
\.venv\Lib\site-packages\openpyxl\packaging
\.venv\Lib\site-packages\openpyxl\pivot
\.venv\Lib\site-packages\openpyxl\reader
\.venv\Lib\site-packages\openpyxl\styles
\.venv\Lib\site-packages\openpyxl\utils
\.venv\Lib\site-packages\openpyxl\workbook
\.venv\Lib\site-packages\openpyxl\worksheet
\.venv\Lib\site-packages\openpyxl\writer
\.venv\Lib\site-packages\openpyxl\xml
\.venv\Lib\site-packages\openpyxl\__pycache__
\.venv\Lib\site-packages\openpyxl\cell\__pycache__
\.venv\Lib\site-packages\openpyxl\chart\__pycache__
\.venv\Lib\site-packages\openpyxl\chartsheet\__pycache__
\.venv\Lib\site-packages\openpyxl\comments\__pycache__
\.venv\Lib\site-packages\openpyxl\compat\__pycache__
\.venv\Lib\site-packages\openpyxl\descriptors\__pycache__
\.venv\Lib\site-packages\openpyxl\drawing\__pycache__
\.venv\Lib\site-packages\openpyxl\formatting\__pycache__
\.venv\Lib\site-packages\openpyxl\formula\__pycache__
\.venv\Lib\site-packages\openpyxl\packaging\__pycache__
\.venv\Lib\site-packages\openpyxl\pivot\__pycache__
\.venv\Lib\site-packages\openpyxl\reader\__pycache__
\.venv\Lib\site-packages\openpyxl\styles\__pycache__
\.venv\Lib\site-packages\openpyxl\utils\__pycache__
\.venv\Lib\site-packages\openpyxl\workbook\external_link
\.venv\Lib\site-packages\openpyxl\workbook\__pycache__
\.venv\Lib\site-packages\openpyxl\workbook\external_link\__pycache__
\.venv\Lib\site-packages\openpyxl\worksheet\__pycache__
\.venv\Lib\site-packages\openpyxl\writer\__pycache__
\.venv\Lib\site-packages\openpyxl\xml\__pycache__
\.venv\Lib\site-packages\opentelemetry\attributes
\.venv\Lib\site-packages\opentelemetry\baggage
\.venv\Lib\site-packages\opentelemetry\context
\.venv\Lib\site-packages\opentelemetry\environment_variables
\.venv\Lib\site-packages\opentelemetry\logs
\.venv\Lib\site-packages\opentelemetry\metrics
\.venv\Lib\site-packages\opentelemetry\propagate
\.venv\Lib\site-packages\opentelemetry\propagators
\.venv\Lib\site-packages\opentelemetry\trace
\.venv\Lib\site-packages\opentelemetry\util
\.venv\Lib\site-packages\opentelemetry\version
\.venv\Lib\site-packages\opentelemetry\_logs
\.venv\Lib\site-packages\opentelemetry\attributes\__pycache__
\.venv\Lib\site-packages\opentelemetry\baggage\propagation
\.venv\Lib\site-packages\opentelemetry\baggage\__pycache__
\.venv\Lib\site-packages\opentelemetry\baggage\propagation\__pycache__
\.venv\Lib\site-packages\opentelemetry\context\__pycache__
\.venv\Lib\site-packages\opentelemetry\environment_variables\__pycache__
\.venv\Lib\site-packages\opentelemetry\logs\_internal
\.venv\Lib\site-packages\opentelemetry\logs\__pycache__
\.venv\Lib\site-packages\opentelemetry\logs\_internal\__pycache__
\.venv\Lib\site-packages\opentelemetry\metrics\_internal
\.venv\Lib\site-packages\opentelemetry\metrics\__pycache__
\.venv\Lib\site-packages\opentelemetry\metrics\_internal\__pycache__
\.venv\Lib\site-packages\opentelemetry\propagate\__pycache__
\.venv\Lib\site-packages\opentelemetry\propagators\__pycache__
\.venv\Lib\site-packages\opentelemetry\trace\propagation
\.venv\Lib\site-packages\opentelemetry\trace\__pycache__
\.venv\Lib\site-packages\opentelemetry\trace\propagation\__pycache__
\.venv\Lib\site-packages\opentelemetry\util\__pycache__
\.venv\Lib\site-packages\opentelemetry\version\__pycache__
\.venv\Lib\site-packages\opentelemetry\_logs\severity
\.venv\Lib\site-packages\opentelemetry\_logs\__pycache__
\.venv\Lib\site-packages\opentelemetry\_logs\severity\__pycache__
\.venv\Lib\site-packages\opentelemetry_api-1.46.1.dist-info\licenses
\.venv\Lib\site-packages\packaging\licenses
\.venv\Lib\site-packages\packaging\__pycache__
\.venv\Lib\site-packages\packaging\licenses\__pycache__
\.venv\Lib\site-packages\packaging-26.4.dist-info\licenses
\.venv\Lib\site-packages\pandas\api
\.venv\Lib\site-packages\pandas\arrays
\.venv\Lib\site-packages\pandas\compat
\.venv\Lib\site-packages\pandas\core
\.venv\Lib\site-packages\pandas\errors
\.venv\Lib\site-packages\pandas\io
\.venv\Lib\site-packages\pandas\plotting
\.venv\Lib\site-packages\pandas\tests
\.venv\Lib\site-packages\pandas\tseries
\.venv\Lib\site-packages\pandas\util
\.venv\Lib\site-packages\pandas\_config
\.venv\Lib\site-packages\pandas\_libs
\.venv\Lib\site-packages\pandas\_testing
\.venv\Lib\site-packages\pandas\__pycache__
\.venv\Lib\site-packages\pandas\api\executors
\.venv\Lib\site-packages\pandas\api\extensions
\.venv\Lib\site-packages\pandas\api\indexers
\.venv\Lib\site-packages\pandas\api\interchange
\.venv\Lib\site-packages\pandas\api\types
\.venv\Lib\site-packages\pandas\api\typing
\.venv\Lib\site-packages\pandas\api\__pycache__
\.venv\Lib\site-packages\pandas\api\executors\__pycache__
\.venv\Lib\site-packages\pandas\api\extensions\__pycache__
\.venv\Lib\site-packages\pandas\api\indexers\__pycache__
\.venv\Lib\site-packages\pandas\api\interchange\__pycache__
\.venv\Lib\site-packages\pandas\api\types\__pycache__
\.venv\Lib\site-packages\pandas\api\typing\__pycache__
\.venv\Lib\site-packages\pandas\arrays\__pycache__
\.venv\Lib\site-packages\pandas\compat\numpy
\.venv\Lib\site-packages\pandas\compat\__pycache__
\.venv\Lib\site-packages\pandas\compat\numpy\__pycache__
\.venv\Lib\site-packages\pandas\core\arrays
\.venv\Lib\site-packages\pandas\core\array_algos
\.venv\Lib\site-packages\pandas\core\computation
\.venv\Lib\site-packages\pandas\core\dtypes
\.venv\Lib\site-packages\pandas\core\groupby
\.venv\Lib\site-packages\pandas\core\indexers
\.venv\Lib\site-packages\pandas\core\indexes
\.venv\Lib\site-packages\pandas\core\interchange
\.venv\Lib\site-packages\pandas\core\internals
\.venv\Lib\site-packages\pandas\core\methods
\.venv\Lib\site-packages\pandas\core\ops
\.venv\Lib\site-packages\pandas\core\reshape
\.venv\Lib\site-packages\pandas\core\sparse
\.venv\Lib\site-packages\pandas\core\strings
\.venv\Lib\site-packages\pandas\core\tools
\.venv\Lib\site-packages\pandas\core\util
\.venv\Lib\site-packages\pandas\core\window
\.venv\Lib\site-packages\pandas\core\_numba
\.venv\Lib\site-packages\pandas\core\__pycache__
\.venv\Lib\site-packages\pandas\core\arrays\arrow
\.venv\Lib\site-packages\pandas\core\arrays\sparse
\.venv\Lib\site-packages\pandas\core\arrays\__pycache__
\.venv\Lib\site-packages\pandas\core\arrays\arrow\__pycache__
\.venv\Lib\site-packages\pandas\core\arrays\sparse\__pycache__
\.venv\Lib\site-packages\pandas\core\array_algos\__pycache__
\.venv\Lib\site-packages\pandas\core\computation\__pycache__
\.venv\Lib\site-packages\pandas\core\dtypes\__pycache__
\.venv\Lib\site-packages\pandas\core\groupby\__pycache__
\.venv\Lib\site-packages\pandas\core\indexers\__pycache__
\.venv\Lib\site-packages\pandas\core\indexes\__pycache__
\.venv\Lib\site-packages\pandas\core\interchange\__pycache__
\.venv\Lib\site-packages\pandas\core\internals\__pycache__
\.venv\Lib\site-packages\pandas\core\methods\__pycache__
\.venv\Lib\site-packages\pandas\core\ops\__pycache__
\.venv\Lib\site-packages\pandas\core\reshape\__pycache__
\.venv\Lib\site-packages\pandas\core\sparse\__pycache__
\.venv\Lib\site-packages\pandas\core\strings\__pycache__
\.venv\Lib\site-packages\pandas\core\tools\__pycache__
\.venv\Lib\site-packages\pandas\core\util\__pycache__
\.venv\Lib\site-packages\pandas\core\window\__pycache__
\.venv\Lib\site-packages\pandas\core\_numba\kernels
\.venv\Lib\site-packages\pandas\core\_numba\__pycache__
\.venv\Lib\site-packages\pandas\core\_numba\kernels\__pycache__
\.venv\Lib\site-packages\pandas\errors\__pycache__
\.venv\Lib\site-packages\pandas\io\clipboard
\.venv\Lib\site-packages\pandas\io\excel
\.venv\Lib\site-packages\pandas\io\formats
\.venv\Lib\site-packages\pandas\io\json
\.venv\Lib\site-packages\pandas\io\parsers
\.venv\Lib\site-packages\pandas\io\sas
\.venv\Lib\site-packages\pandas\io\__pycache__
\.venv\Lib\site-packages\pandas\io\clipboard\__pycache__
\.venv\Lib\site-packages\pandas\io\excel\__pycache__
\.venv\Lib\site-packages\pandas\io\formats\templates
\.venv\Lib\site-packages\pandas\io\formats\__pycache__
\.venv\Lib\site-packages\pandas\io\json\__pycache__
\.venv\Lib\site-packages\pandas\io\parsers\__pycache__
\.venv\Lib\site-packages\pandas\io\sas\__pycache__
\.venv\Lib\site-packages\pandas\plotting\_matplotlib
\.venv\Lib\site-packages\pandas\plotting\__pycache__
\.venv\Lib\site-packages\pandas\plotting\_matplotlib\__pycache__
\.venv\Lib\site-packages\pandas\tests\api
\.venv\Lib\site-packages\pandas\tests\apply
\.venv\Lib\site-packages\pandas\tests\arithmetic
\.venv\Lib\site-packages\pandas\tests\arrays
\.venv\Lib\site-packages\pandas\tests\base
\.venv\Lib\site-packages\pandas\tests\computation
\.venv\Lib\site-packages\pandas\tests\config
\.venv\Lib\site-packages\pandas\tests\construction
\.venv\Lib\site-packages\pandas\tests\copy_view
\.venv\Lib\site-packages\pandas\tests\dtypes
\.venv\Lib\site-packages\pandas\tests\extension
\.venv\Lib\site-packages\pandas\tests\frame
\.venv\Lib\site-packages\pandas\tests\generic
\.venv\Lib\site-packages\pandas\tests\groupby
\.venv\Lib\site-packages\pandas\tests\indexes
\.venv\Lib\site-packages\pandas\tests\indexing
\.venv\Lib\site-packages\pandas\tests\interchange
\.venv\Lib\site-packages\pandas\tests\internals
\.venv\Lib\site-packages\pandas\tests\io
\.venv\Lib\site-packages\pandas\tests\libs
\.venv\Lib\site-packages\pandas\tests\plotting
\.venv\Lib\site-packages\pandas\tests\reductions
\.venv\Lib\site-packages\pandas\tests\resample
\.venv\Lib\site-packages\pandas\tests\reshape
\.venv\Lib\site-packages\pandas\tests\scalar
\.venv\Lib\site-packages\pandas\tests\series
\.venv\Lib\site-packages\pandas\tests\strings
\.venv\Lib\site-packages\pandas\tests\tools
\.venv\Lib\site-packages\pandas\tests\tseries
\.venv\Lib\site-packages\pandas\tests\tslibs
\.venv\Lib\site-packages\pandas\tests\util
\.venv\Lib\site-packages\pandas\tests\window
\.venv\Lib\site-packages\pandas\tests\__pycache__
\.venv\Lib\site-packages\pandas\tests\api\__pycache__
\.venv\Lib\site-packages\pandas\tests\apply\__pycache__
\.venv\Lib\site-packages\pandas\tests\arithmetic\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\arrow
\.venv\Lib\site-packages\pandas\tests\arrays\boolean
\.venv\Lib\site-packages\pandas\tests\arrays\categorical
\.venv\Lib\site-packages\pandas\tests\arrays\datetimes
\.venv\Lib\site-packages\pandas\tests\arrays\floating
\.venv\Lib\site-packages\pandas\tests\arrays\integer
\.venv\Lib\site-packages\pandas\tests\arrays\interval
\.venv\Lib\site-packages\pandas\tests\arrays\masked
\.venv\Lib\site-packages\pandas\tests\arrays\numpy_
\.venv\Lib\site-packages\pandas\tests\arrays\period
\.venv\Lib\site-packages\pandas\tests\arrays\sparse
\.venv\Lib\site-packages\pandas\tests\arrays\string_
\.venv\Lib\site-packages\pandas\tests\arrays\timedeltas
\.venv\Lib\site-packages\pandas\tests\arrays\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\arrow\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\boolean\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\categorical\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\datetimes\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\floating\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\integer\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\interval\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\masked\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\numpy_\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\period\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\sparse\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\string_\__pycache__
\.venv\Lib\site-packages\pandas\tests\arrays\timedeltas\__pycache__
\.venv\Lib\site-packages\pandas\tests\base\__pycache__
\.venv\Lib\site-packages\pandas\tests\computation\__pycache__
\.venv\Lib\site-packages\pandas\tests\config\__pycache__
\.venv\Lib\site-packages\pandas\tests\construction\__pycache__
\.venv\Lib\site-packages\pandas\tests\copy_view\index
\.venv\Lib\site-packages\pandas\tests\copy_view\__pycache__
\.venv\Lib\site-packages\pandas\tests\copy_view\index\__pycache__
\.venv\Lib\site-packages\pandas\tests\dtypes\cast
\.venv\Lib\site-packages\pandas\tests\dtypes\__pycache__
\.venv\Lib\site-packages\pandas\tests\dtypes\cast\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\array_with_attr
\.venv\Lib\site-packages\pandas\tests\extension\base
\.venv\Lib\site-packages\pandas\tests\extension\date
\.venv\Lib\site-packages\pandas\tests\extension\decimal
\.venv\Lib\site-packages\pandas\tests\extension\json
\.venv\Lib\site-packages\pandas\tests\extension\list
\.venv\Lib\site-packages\pandas\tests\extension\uuid
\.venv\Lib\site-packages\pandas\tests\extension\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\array_with_attr\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\base\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\date\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\decimal\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\json\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\list\__pycache__
\.venv\Lib\site-packages\pandas\tests\extension\uuid\__pycache__
\.venv\Lib\site-packages\pandas\tests\frame\constructors
\.venv\Lib\site-packages\pandas\tests\frame\indexing
\.venv\Lib\site-packages\pandas\tests\frame\methods
\.venv\Lib\site-packages\pandas\tests\frame\__pycache__
\.venv\Lib\site-packages\pandas\tests\frame\constructors\__pycache__
\.venv\Lib\site-packages\pandas\tests\frame\indexing\__pycache__
\.venv\Lib\site-packages\pandas\tests\frame\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\generic\__pycache__
\.venv\Lib\site-packages\pandas\tests\groupby\aggregate
\.venv\Lib\site-packages\pandas\tests\groupby\methods
\.venv\Lib\site-packages\pandas\tests\groupby\transform
\.venv\Lib\site-packages\pandas\tests\groupby\__pycache__
\.venv\Lib\site-packages\pandas\tests\groupby\aggregate\__pycache__
\.venv\Lib\site-packages\pandas\tests\groupby\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\groupby\transform\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\base_class
\.venv\Lib\site-packages\pandas\tests\indexes\categorical
\.venv\Lib\site-packages\pandas\tests\indexes\datetimelike_
\.venv\Lib\site-packages\pandas\tests\indexes\datetimes
\.venv\Lib\site-packages\pandas\tests\indexes\interval
\.venv\Lib\site-packages\pandas\tests\indexes\multi
\.venv\Lib\site-packages\pandas\tests\indexes\numeric
\.venv\Lib\site-packages\pandas\tests\indexes\object
\.venv\Lib\site-packages\pandas\tests\indexes\period
\.venv\Lib\site-packages\pandas\tests\indexes\ranges
\.venv\Lib\site-packages\pandas\tests\indexes\string
\.venv\Lib\site-packages\pandas\tests\indexes\timedeltas
\.venv\Lib\site-packages\pandas\tests\indexes\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\base_class\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\categorical\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\datetimelike_\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\datetimes\methods
\.venv\Lib\site-packages\pandas\tests\indexes\datetimes\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\datetimes\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\interval\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\multi\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\numeric\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\object\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\period\methods
\.venv\Lib\site-packages\pandas\tests\indexes\period\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\period\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\ranges\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\string\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\timedeltas\methods
\.venv\Lib\site-packages\pandas\tests\indexes\timedeltas\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexes\timedeltas\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexing\interval
\.venv\Lib\site-packages\pandas\tests\indexing\multiindex
\.venv\Lib\site-packages\pandas\tests\indexing\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexing\interval\__pycache__
\.venv\Lib\site-packages\pandas\tests\indexing\multiindex\__pycache__
\.venv\Lib\site-packages\pandas\tests\interchange\__pycache__
\.venv\Lib\site-packages\pandas\tests\internals\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\excel
\.venv\Lib\site-packages\pandas\tests\io\formats
\.venv\Lib\site-packages\pandas\tests\io\json
\.venv\Lib\site-packages\pandas\tests\io\parser
\.venv\Lib\site-packages\pandas\tests\io\pytables
\.venv\Lib\site-packages\pandas\tests\io\sas
\.venv\Lib\site-packages\pandas\tests\io\xml
\.venv\Lib\site-packages\pandas\tests\io\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\excel\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\formats\style
\.venv\Lib\site-packages\pandas\tests\io\formats\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\formats\style\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\json\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\parser\common
\.venv\Lib\site-packages\pandas\tests\io\parser\dtypes
\.venv\Lib\site-packages\pandas\tests\io\parser\usecols
\.venv\Lib\site-packages\pandas\tests\io\parser\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\parser\common\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\parser\dtypes\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\parser\usecols\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\pytables\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\sas\__pycache__
\.venv\Lib\site-packages\pandas\tests\io\xml\__pycache__
\.venv\Lib\site-packages\pandas\tests\libs\__pycache__
\.venv\Lib\site-packages\pandas\tests\plotting\frame
\.venv\Lib\site-packages\pandas\tests\plotting\__pycache__
\.venv\Lib\site-packages\pandas\tests\plotting\frame\__pycache__
\.venv\Lib\site-packages\pandas\tests\reductions\__pycache__
\.venv\Lib\site-packages\pandas\tests\resample\__pycache__
\.venv\Lib\site-packages\pandas\tests\reshape\concat
\.venv\Lib\site-packages\pandas\tests\reshape\merge
\.venv\Lib\site-packages\pandas\tests\reshape\__pycache__
\.venv\Lib\site-packages\pandas\tests\reshape\concat\__pycache__
\.venv\Lib\site-packages\pandas\tests\reshape\merge\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\interval
\.venv\Lib\site-packages\pandas\tests\scalar\period
\.venv\Lib\site-packages\pandas\tests\scalar\timedelta
\.venv\Lib\site-packages\pandas\tests\scalar\timestamp
\.venv\Lib\site-packages\pandas\tests\scalar\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\interval\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\period\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\timedelta\methods
\.venv\Lib\site-packages\pandas\tests\scalar\timedelta\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\timedelta\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\timestamp\methods
\.venv\Lib\site-packages\pandas\tests\scalar\timestamp\__pycache__
\.venv\Lib\site-packages\pandas\tests\scalar\timestamp\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\series\accessors
\.venv\Lib\site-packages\pandas\tests\series\indexing
\.venv\Lib\site-packages\pandas\tests\series\methods
\.venv\Lib\site-packages\pandas\tests\series\__pycache__
\.venv\Lib\site-packages\pandas\tests\series\accessors\__pycache__
\.venv\Lib\site-packages\pandas\tests\series\indexing\__pycache__
\.venv\Lib\site-packages\pandas\tests\series\methods\__pycache__
\.venv\Lib\site-packages\pandas\tests\strings\__pycache__
\.venv\Lib\site-packages\pandas\tests\tools\__pycache__
\.venv\Lib\site-packages\pandas\tests\tseries\frequencies
\.venv\Lib\site-packages\pandas\tests\tseries\holiday
\.venv\Lib\site-packages\pandas\tests\tseries\offsets
\.venv\Lib\site-packages\pandas\tests\tseries\__pycache__
\.venv\Lib\site-packages\pandas\tests\tseries\frequencies\__pycache__
\.venv\Lib\site-packages\pandas\tests\tseries\holiday\__pycache__
\.venv\Lib\site-packages\pandas\tests\tseries\offsets\__pycache__
\.venv\Lib\site-packages\pandas\tests\tslibs\__pycache__
\.venv\Lib\site-packages\pandas\tests\util\__pycache__
\.venv\Lib\site-packages\pandas\tests\window\moments
\.venv\Lib\site-packages\pandas\tests\window\__pycache__
\.venv\Lib\site-packages\pandas\tests\window\moments\__pycache__
\.venv\Lib\site-packages\pandas\tseries\__pycache__
\.venv\Lib\site-packages\pandas\util\version
\.venv\Lib\site-packages\pandas\util\__pycache__
\.venv\Lib\site-packages\pandas\util\version\__pycache__
\.venv\Lib\site-packages\pandas\_config\__pycache__
\.venv\Lib\site-packages\pandas\_libs\tslibs
\.venv\Lib\site-packages\pandas\_libs\window
\.venv\Lib\site-packages\pandas\_libs\__pycache__
\.venv\Lib\site-packages\pandas\_libs\tslibs\__pycache__
\.venv\Lib\site-packages\pandas\_libs\window\__pycache__
\.venv\Lib\site-packages\pandas\_testing\__pycache__
\.venv\Lib\site-packages\pandas-3.1.2.dist-info\licenses
\.venv\Lib\site-packages\pandas-3.1.2.dist-info\licenses\LICENSES
\.venv\Lib\site-packages\pandas-3.1.2.dist-info\licenses\subprojects
\.venv\Lib\site-packages\pandas-3.1.2.dist-info\licenses\subprojects\fast_float-8.2.10
\.venv\Lib\site-packages\patsy\__pycache__
\.venv\Lib\site-packages\patsy-1.0.3.dist-info\licenses
\.venv\Lib\site-packages\pip\_internal
\.venv\Lib\site-packages\pip\_vendor
\.venv\Lib\site-packages\pip\__pycache__
\.venv\Lib\site-packages\pip\_internal\cli
\.venv\Lib\site-packages\pip\_internal\commands
\.venv\Lib\site-packages\pip\_internal\distributions
\.venv\Lib\site-packages\pip\_internal\index
\.venv\Lib\site-packages\pip\_internal\locations
\.venv\Lib\site-packages\pip\_internal\metadata
\.venv\Lib\site-packages\pip\_internal\models
\.venv\Lib\site-packages\pip\_internal\network
\.venv\Lib\site-packages\pip\_internal\operations
\.venv\Lib\site-packages\pip\_internal\req
\.venv\Lib\site-packages\pip\_internal\resolution
\.venv\Lib\site-packages\pip\_internal\utils
\.venv\Lib\site-packages\pip\_internal\vcs
\.venv\Lib\site-packages\pip\_internal\__pycache__
\.venv\Lib\site-packages\pip\_internal\cli\__pycache__
\.venv\Lib\site-packages\pip\_internal\commands\__pycache__
\.venv\Lib\site-packages\pip\_internal\distributions\__pycache__
\.venv\Lib\site-packages\pip\_internal\index\__pycache__
\.venv\Lib\site-packages\pip\_internal\locations\__pycache__
\.venv\Lib\site-packages\pip\_internal\metadata\importlib
\.venv\Lib\site-packages\pip\_internal\metadata\__pycache__
\.venv\Lib\site-packages\pip\_internal\metadata\importlib\__pycache__
\.venv\Lib\site-packages\pip\_internal\models\__pycache__
\.venv\Lib\site-packages\pip\_internal\network\__pycache__
\.venv\Lib\site-packages\pip\_internal\operations\install
\.venv\Lib\site-packages\pip\_internal\operations\__pycache__
\.venv\Lib\site-packages\pip\_internal\operations\install\__pycache__
\.venv\Lib\site-packages\pip\_internal\req\__pycache__
\.venv\Lib\site-packages\pip\_internal\resolution\legacy
\.venv\Lib\site-packages\pip\_internal\resolution\resolvelib
\.venv\Lib\site-packages\pip\_internal\resolution\__pycache__
\.venv\Lib\site-packages\pip\_internal\resolution\legacy\__pycache__
\.venv\Lib\site-packages\pip\_internal\resolution\resolvelib\__pycache__
\.venv\Lib\site-packages\pip\_internal\utils\__pycache__
\.venv\Lib\site-packages\pip\_internal\vcs\__pycache__
\.venv\Lib\site-packages\pip\_vendor\cachecontrol
\.venv\Lib\site-packages\pip\_vendor\certifi
\.venv\Lib\site-packages\pip\_vendor\distlib
\.venv\Lib\site-packages\pip\_vendor\distro
\.venv\Lib\site-packages\pip\_vendor\idna
\.venv\Lib\site-packages\pip\_vendor\msgpack
\.venv\Lib\site-packages\pip\_vendor\packaging
\.venv\Lib\site-packages\pip\_vendor\pkg_resources
\.venv\Lib\site-packages\pip\_vendor\platformdirs
\.venv\Lib\site-packages\pip\_vendor\pygments
\.venv\Lib\site-packages\pip\_vendor\pyproject_hooks
\.venv\Lib\site-packages\pip\_vendor\requests
\.venv\Lib\site-packages\pip\_vendor\resolvelib
\.venv\Lib\site-packages\pip\_vendor\rich
\.venv\Lib\site-packages\pip\_vendor\tomli
\.venv\Lib\site-packages\pip\_vendor\truststore
\.venv\Lib\site-packages\pip\_vendor\urllib3
\.venv\Lib\site-packages\pip\_vendor\__pycache__
\.venv\Lib\site-packages\pip\_vendor\cachecontrol\caches
\.venv\Lib\site-packages\pip\_vendor\cachecontrol\__pycache__
\.venv\Lib\site-packages\pip\_vendor\cachecontrol\caches\__pycache__
\.venv\Lib\site-packages\pip\_vendor\certifi\__pycache__
\.venv\Lib\site-packages\pip\_vendor\distlib\__pycache__
\.venv\Lib\site-packages\pip\_vendor\distro\__pycache__
\.venv\Lib\site-packages\pip\_vendor\idna\__pycache__
\.venv\Lib\site-packages\pip\_vendor\msgpack\__pycache__
\.venv\Lib\site-packages\pip\_vendor\packaging\licenses
\.venv\Lib\site-packages\pip\_vendor\packaging\__pycache__
\.venv\Lib\site-packages\pip\_vendor\packaging\licenses\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pkg_resources\__pycache__
\.venv\Lib\site-packages\pip\_vendor\platformdirs\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pygments\filters
\.venv\Lib\site-packages\pip\_vendor\pygments\formatters
\.venv\Lib\site-packages\pip\_vendor\pygments\lexers
\.venv\Lib\site-packages\pip\_vendor\pygments\styles
\.venv\Lib\site-packages\pip\_vendor\pygments\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pygments\filters\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pygments\formatters\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pygments\lexers\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pygments\styles\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pyproject_hooks\_in_process
\.venv\Lib\site-packages\pip\_vendor\pyproject_hooks\__pycache__
\.venv\Lib\site-packages\pip\_vendor\pyproject_hooks\_in_process\__pycache__
\.venv\Lib\site-packages\pip\_vendor\requests\__pycache__
\.venv\Lib\site-packages\pip\_vendor\resolvelib\compat
\.venv\Lib\site-packages\pip\_vendor\resolvelib\__pycache__
\.venv\Lib\site-packages\pip\_vendor\resolvelib\compat\__pycache__
\.venv\Lib\site-packages\pip\_vendor\rich\__pycache__
\.venv\Lib\site-packages\pip\_vendor\tomli\__pycache__
\.venv\Lib\site-packages\pip\_vendor\truststore\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\contrib
\.venv\Lib\site-packages\pip\_vendor\urllib3\packages
\.venv\Lib\site-packages\pip\_vendor\urllib3\util
\.venv\Lib\site-packages\pip\_vendor\urllib3\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\contrib\_securetransport
\.venv\Lib\site-packages\pip\_vendor\urllib3\contrib\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\contrib\_securetransport\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\packages\backports
\.venv\Lib\site-packages\pip\_vendor\urllib3\packages\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\packages\backports\__pycache__
\.venv\Lib\site-packages\pip\_vendor\urllib3\util\__pycache__
\.venv\Lib\site-packages\pydantic\deprecated
\.venv\Lib\site-packages\pydantic\experimental
\.venv\Lib\site-packages\pydantic\plugin
\.venv\Lib\site-packages\pydantic\v1
\.venv\Lib\site-packages\pydantic\_internal
\.venv\Lib\site-packages\pydantic\__pycache__
\.venv\Lib\site-packages\pydantic\deprecated\__pycache__
\.venv\Lib\site-packages\pydantic\experimental\__pycache__
\.venv\Lib\site-packages\pydantic\plugin\__pycache__
\.venv\Lib\site-packages\pydantic\v1\__pycache__
\.venv\Lib\site-packages\pydantic\_internal\__pycache__
\.venv\Lib\site-packages\pydantic-2.14.4.dist-info\licenses
\.venv\Lib\site-packages\pydantic_core\_pydantic_core
\.venv\Lib\site-packages\pydantic_core\__pycache__
\.venv\Lib\site-packages\pydantic_core-2.50.5.dist-info\licenses
\.venv\Lib\site-packages\pydantic_core-2.50.5.dist-info\sboms
\.venv\Lib\site-packages\python_dateutil-4.0.0.dist-info\licenses
\.venv\Lib\site-packages\python_docx-1.2.0.dist-info\licenses
\.venv\Lib\site-packages\python_dotenv-1.2.4.dist-info\licenses
\.venv\Lib\site-packages\python_multipart\__pycache__
\.venv\Lib\site-packages\python_multipart-0.0.34.dist-info\licenses
\.venv\Lib\site-packages\scikit_learn-1.9.1.dist-info\licenses
\.venv\Lib\site-packages\scipy\cluster
\.venv\Lib\site-packages\scipy\constants
\.venv\Lib\site-packages\scipy\datasets
\.venv\Lib\site-packages\scipy\differentiate
\.venv\Lib\site-packages\scipy\fft
\.venv\Lib\site-packages\scipy\fftpack
\.venv\Lib\site-packages\scipy\integrate
\.venv\Lib\site-packages\scipy\interpolate
\.venv\Lib\site-packages\scipy\io
\.venv\Lib\site-packages\scipy\linalg
\.venv\Lib\site-packages\scipy\misc
\.venv\Lib\site-packages\scipy\ndimage
\.venv\Lib\site-packages\scipy\odr
\.venv\Lib\site-packages\scipy\optimize
\.venv\Lib\site-packages\scipy\signal
\.venv\Lib\site-packages\scipy\sparse
\.venv\Lib\site-packages\scipy\spatial
\.venv\Lib\site-packages\scipy\special
\.venv\Lib\site-packages\scipy\stats
\.venv\Lib\site-packages\scipy\_external
\.venv\Lib\site-packages\scipy\_lib
\.venv\Lib\site-packages\scipy\__pycache__
\.venv\Lib\site-packages\scipy\cluster\hierarchy
\.venv\Lib\site-packages\scipy\cluster\vq
\.venv\Lib\site-packages\scipy\cluster\__pycache__
\.venv\Lib\site-packages\scipy\cluster\hierarchy\tests
\.venv\Lib\site-packages\scipy\cluster\hierarchy\__pycache__
\.venv\Lib\site-packages\scipy\cluster\hierarchy\tests\__pycache__
\.venv\Lib\site-packages\scipy\cluster\vq\tests
\.venv\Lib\site-packages\scipy\cluster\vq\__pycache__
\.venv\Lib\site-packages\scipy\cluster\vq\tests\__pycache__
\.venv\Lib\site-packages\scipy\constants\tests
\.venv\Lib\site-packages\scipy\constants\__pycache__
\.venv\Lib\site-packages\scipy\constants\tests\__pycache__
\.venv\Lib\site-packages\scipy\datasets\tests
\.venv\Lib\site-packages\scipy\datasets\__pycache__
\.venv\Lib\site-packages\scipy\datasets\tests\__pycache__
\.venv\Lib\site-packages\scipy\differentiate\tests
\.venv\Lib\site-packages\scipy\differentiate\__pycache__
\.venv\Lib\site-packages\scipy\differentiate\tests\__pycache__
\.venv\Lib\site-packages\scipy\fft\tests
\.venv\Lib\site-packages\scipy\fft\_duccfft
\.venv\Lib\site-packages\scipy\fft\__pycache__
\.venv\Lib\site-packages\scipy\fft\tests\__pycache__
\.venv\Lib\site-packages\scipy\fft\_duccfft\tests
\.venv\Lib\site-packages\scipy\fft\_duccfft\__pycache__
\.venv\Lib\site-packages\scipy\fft\_duccfft\tests\__pycache__
\.venv\Lib\site-packages\scipy\fftpack\tests
\.venv\Lib\site-packages\scipy\fftpack\__pycache__
\.venv\Lib\site-packages\scipy\fftpack\tests\__pycache__
\.venv\Lib\site-packages\scipy\integrate\tests
\.venv\Lib\site-packages\scipy\integrate\_ivp
\.venv\Lib\site-packages\scipy\integrate\_rules
\.venv\Lib\site-packages\scipy\integrate\__pycache__
\.venv\Lib\site-packages\scipy\integrate\tests\__pycache__
\.venv\Lib\site-packages\scipy\integrate\_ivp\tests
\.venv\Lib\site-packages\scipy\integrate\_ivp\__pycache__
\.venv\Lib\site-packages\scipy\integrate\_ivp\tests\__pycache__
\.venv\Lib\site-packages\scipy\integrate\_rules\__pycache__
\.venv\Lib\site-packages\scipy\interpolate\tests
\.venv\Lib\site-packages\scipy\interpolate\__pycache__
\.venv\Lib\site-packages\scipy\interpolate\tests\data
\.venv\Lib\site-packages\scipy\interpolate\tests\__pycache__
\.venv\Lib\site-packages\scipy\io\arff
\.venv\Lib\site-packages\scipy\io\matlab
\.venv\Lib\site-packages\scipy\io\tests
\.venv\Lib\site-packages\scipy\io\_fast_matrix_market
\.venv\Lib\site-packages\scipy\io\_harwell_boeing
\.venv\Lib\site-packages\scipy\io\__pycache__
\.venv\Lib\site-packages\scipy\io\arff\tests
\.venv\Lib\site-packages\scipy\io\arff\__pycache__
\.venv\Lib\site-packages\scipy\io\arff\tests\data
\.venv\Lib\site-packages\scipy\io\arff\tests\__pycache__
\.venv\Lib\site-packages\scipy\io\matlab\tests
\.venv\Lib\site-packages\scipy\io\matlab\__pycache__
\.venv\Lib\site-packages\scipy\io\matlab\tests\data
\.venv\Lib\site-packages\scipy\io\matlab\tests\__pycache__
\.venv\Lib\site-packages\scipy\io\tests\data
\.venv\Lib\site-packages\scipy\io\tests\__pycache__
\.venv\Lib\site-packages\scipy\io\_fast_matrix_market\__pycache__
\.venv\Lib\site-packages\scipy\io\_harwell_boeing\tests
\.venv\Lib\site-packages\scipy\io\_harwell_boeing\__pycache__
\.venv\Lib\site-packages\scipy\io\_harwell_boeing\tests\__pycache__
\.venv\Lib\site-packages\scipy\linalg\tests
\.venv\Lib\site-packages\scipy\linalg\__pycache__
\.venv\Lib\site-packages\scipy\linalg\tests\data
\.venv\Lib\site-packages\scipy\linalg\tests\_cython_examples
\.venv\Lib\site-packages\scipy\linalg\tests\__pycache__
\.venv\Lib\site-packages\scipy\misc\__pycache__
\.venv\Lib\site-packages\scipy\ndimage\tests
\.venv\Lib\site-packages\scipy\ndimage\__pycache__
\.venv\Lib\site-packages\scipy\ndimage\tests\data
\.venv\Lib\site-packages\scipy\ndimage\tests\__pycache__
\.venv\Lib\site-packages\scipy\odr\tests
\.venv\Lib\site-packages\scipy\odr\__pycache__
\.venv\Lib\site-packages\scipy\odr\tests\__pycache__
\.venv\Lib\site-packages\scipy\optimize\cython_optimize
\.venv\Lib\site-packages\scipy\optimize\tests
\.venv\Lib\site-packages\scipy\optimize\_highspy
\.venv\Lib\site-packages\scipy\optimize\_lsq
\.venv\Lib\site-packages\scipy\optimize\_shgo_lib
\.venv\Lib\site-packages\scipy\optimize\_trlib
\.venv\Lib\site-packages\scipy\optimize\_trustregion_constr
\.venv\Lib\site-packages\scipy\optimize\__pycache__
\.venv\Lib\site-packages\scipy\optimize\cython_optimize\__pycache__
\.venv\Lib\site-packages\scipy\optimize\tests\_cython_examples
\.venv\Lib\site-packages\scipy\optimize\tests\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_highspy\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_lsq\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_shgo_lib\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_trlib\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_trustregion_constr\tests
\.venv\Lib\site-packages\scipy\optimize\_trustregion_constr\__pycache__
\.venv\Lib\site-packages\scipy\optimize\_trustregion_constr\tests\__pycache__
\.venv\Lib\site-packages\scipy\signal\tests
\.venv\Lib\site-packages\scipy\signal\windows
\.venv\Lib\site-packages\scipy\signal\__pycache__
\.venv\Lib\site-packages\scipy\signal\tests\data
\.venv\Lib\site-packages\scipy\signal\tests\__pycache__
\.venv\Lib\site-packages\scipy\signal\windows\__pycache__
\.venv\Lib\site-packages\scipy\sparse\csgraph
\.venv\Lib\site-packages\scipy\sparse\linalg
\.venv\Lib\site-packages\scipy\sparse\tests
\.venv\Lib\site-packages\scipy\sparse\__pycache__
\.venv\Lib\site-packages\scipy\sparse\csgraph\tests
\.venv\Lib\site-packages\scipy\sparse\csgraph\__pycache__
\.venv\Lib\site-packages\scipy\sparse\csgraph\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_dsolve
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen
\.venv\Lib\site-packages\scipy\sparse\linalg\_isolve
\.venv\Lib\site-packages\scipy\sparse\linalg\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_dsolve\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_dsolve\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_dsolve\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\arpack
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\lobpcg
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\arpack\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\arpack\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\arpack\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\lobpcg\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\lobpcg\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\lobpcg\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_eigen\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_isolve\tests
\.venv\Lib\site-packages\scipy\sparse\linalg\_isolve\__pycache__
\.venv\Lib\site-packages\scipy\sparse\linalg\_isolve\tests\__pycache__
\.venv\Lib\site-packages\scipy\sparse\tests\__pycache__
\.venv\Lib\site-packages\scipy\spatial\qhull_src
\.venv\Lib\site-packages\scipy\spatial\tests
\.venv\Lib\site-packages\scipy\spatial\transform
\.venv\Lib\site-packages\scipy\spatial\__pycache__
\.venv\Lib\site-packages\scipy\spatial\tests\data
\.venv\Lib\site-packages\scipy\spatial\tests\__pycache__
\.venv\Lib\site-packages\scipy\spatial\transform\tests
\.venv\Lib\site-packages\scipy\spatial\transform\__pycache__
\.venv\Lib\site-packages\scipy\spatial\transform\tests\__pycache__
\.venv\Lib\site-packages\scipy\special\tests
\.venv\Lib\site-packages\scipy\special\_precompute
\.venv\Lib\site-packages\scipy\special\__pycache__
\.venv\Lib\site-packages\scipy\special\tests\data
\.venv\Lib\site-packages\scipy\special\tests\_cython_examples
\.venv\Lib\site-packages\scipy\special\tests\__pycache__
\.venv\Lib\site-packages\scipy\special\tests\data\__pycache__
\.venv\Lib\site-packages\scipy\special\_precompute\__pycache__
\.venv\Lib\site-packages\scipy\stats\tests
\.venv\Lib\site-packages\scipy\stats\_levy_stable
\.venv\Lib\site-packages\scipy\stats\_rcont
\.venv\Lib\site-packages\scipy\stats\_unuran
\.venv\Lib\site-packages\scipy\stats\__pycache__
\.venv\Lib\site-packages\scipy\stats\tests\data
\.venv\Lib\site-packages\scipy\stats\tests\test_generation
\.venv\Lib\site-packages\scipy\stats\tests\__pycache__
\.venv\Lib\site-packages\scipy\stats\tests\data\levy_stable
\.venv\Lib\site-packages\scipy\stats\tests\data\nist_anova
\.venv\Lib\site-packages\scipy\stats\tests\data\nist_linregress
\.venv\Lib\site-packages\scipy\stats\tests\data\__pycache__
\.venv\Lib\site-packages\scipy\stats\tests\test_generation\__pycache__
\.venv\Lib\site-packages\scipy\stats\_levy_stable\__pycache__
\.venv\Lib\site-packages\scipy\stats\_rcont\__pycache__
\.venv\Lib\site-packages\scipy\stats\_unuran\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat
\.venv\Lib\site-packages\scipy\_external\array_api_extra
\.venv\Lib\site-packages\scipy\_external\cobyqa
\.venv\Lib\site-packages\scipy\_external\packaging_version
\.venv\Lib\site-packages\scipy\_external\pyprima
\.venv\Lib\site-packages\scipy\_external\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\common
\.venv\Lib\site-packages\scipy\_external\array_api_compat\cupy
\.venv\Lib\site-packages\scipy\_external\array_api_compat\dask
\.venv\Lib\site-packages\scipy\_external\array_api_compat\numpy
\.venv\Lib\site-packages\scipy\_external\array_api_compat\torch
\.venv\Lib\site-packages\scipy\_external\array_api_compat\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\common\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\cupy\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\dask\array
\.venv\Lib\site-packages\scipy\_external\array_api_compat\dask\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\dask\array\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\numpy\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_compat\torch\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_extra\_lib
\.venv\Lib\site-packages\scipy\_external\array_api_extra\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_extra\_lib\_utils
\.venv\Lib\site-packages\scipy\_external\array_api_extra\_lib\__pycache__
\.venv\Lib\site-packages\scipy\_external\array_api_extra\_lib\_utils\__pycache__
\.venv\Lib\site-packages\scipy\_external\cobyqa\subsolvers
\.venv\Lib\site-packages\scipy\_external\cobyqa\utils
\.venv\Lib\site-packages\scipy\_external\cobyqa\__pycache__
\.venv\Lib\site-packages\scipy\_external\cobyqa\subsolvers\__pycache__
\.venv\Lib\site-packages\scipy\_external\cobyqa\utils\__pycache__
\.venv\Lib\site-packages\scipy\_external\packaging_version\__pycache__
\.venv\Lib\site-packages\scipy\_external\pyprima\cobyla
\.venv\Lib\site-packages\scipy\_external\pyprima\common
\.venv\Lib\site-packages\scipy\_external\pyprima\__pycache__
\.venv\Lib\site-packages\scipy\_external\pyprima\cobyla\__pycache__
\.venv\Lib\site-packages\scipy\_external\pyprima\common\__pycache__
\.venv\Lib\site-packages\scipy\_lib\tests
\.venv\Lib\site-packages\scipy\_lib\_uarray
\.venv\Lib\site-packages\scipy\_lib\__pycache__
\.venv\Lib\site-packages\scipy\_lib\tests\__pycache__
\.venv\Lib\site-packages\scipy\_lib\_uarray\__pycache__
\.venv\Lib\site-packages\sklearn\.libs
\.venv\Lib\site-packages\sklearn\callback
\.venv\Lib\site-packages\sklearn\cluster
\.venv\Lib\site-packages\sklearn\compose
\.venv\Lib\site-packages\sklearn\covariance
\.venv\Lib\site-packages\sklearn\cross_decomposition
\.venv\Lib\site-packages\sklearn\datasets
\.venv\Lib\site-packages\sklearn\decomposition
\.venv\Lib\site-packages\sklearn\ensemble
\.venv\Lib\site-packages\sklearn\experimental
\.venv\Lib\site-packages\sklearn\externals
\.venv\Lib\site-packages\sklearn\feature_extraction
\.venv\Lib\site-packages\sklearn\feature_selection
\.venv\Lib\site-packages\sklearn\frozen
\.venv\Lib\site-packages\sklearn\gaussian_process
\.venv\Lib\site-packages\sklearn\impute
\.venv\Lib\site-packages\sklearn\inspection
\.venv\Lib\site-packages\sklearn\linear_model
\.venv\Lib\site-packages\sklearn\manifold
\.venv\Lib\site-packages\sklearn\metrics
\.venv\Lib\site-packages\sklearn\mixture
\.venv\Lib\site-packages\sklearn\model_selection
\.venv\Lib\site-packages\sklearn\neighbors
\.venv\Lib\site-packages\sklearn\neural_network
\.venv\Lib\site-packages\sklearn\preprocessing
\.venv\Lib\site-packages\sklearn\semi_supervised
\.venv\Lib\site-packages\sklearn\svm
\.venv\Lib\site-packages\sklearn\tests
\.venv\Lib\site-packages\sklearn\tree
\.venv\Lib\site-packages\sklearn\utils
\.venv\Lib\site-packages\sklearn\_build_utils
\.venv\Lib\site-packages\sklearn\_loss
\.venv\Lib\site-packages\sklearn\__check_build
\.venv\Lib\site-packages\sklearn\__pycache__
\.venv\Lib\site-packages\sklearn\callback\tests
\.venv\Lib\site-packages\sklearn\callback\__pycache__
\.venv\Lib\site-packages\sklearn\callback\tests\__pycache__
\.venv\Lib\site-packages\sklearn\cluster\tests
\.venv\Lib\site-packages\sklearn\cluster\_hdbscan
\.venv\Lib\site-packages\sklearn\cluster\__pycache__
\.venv\Lib\site-packages\sklearn\cluster\tests\__pycache__
\.venv\Lib\site-packages\sklearn\cluster\_hdbscan\tests
\.venv\Lib\site-packages\sklearn\cluster\_hdbscan\__pycache__
\.venv\Lib\site-packages\sklearn\cluster\_hdbscan\tests\__pycache__
\.venv\Lib\site-packages\sklearn\compose\tests
\.venv\Lib\site-packages\sklearn\compose\__pycache__
\.venv\Lib\site-packages\sklearn\compose\tests\__pycache__
\.venv\Lib\site-packages\sklearn\covariance\tests
\.venv\Lib\site-packages\sklearn\covariance\__pycache__
\.venv\Lib\site-packages\sklearn\covariance\tests\__pycache__
\.venv\Lib\site-packages\sklearn\cross_decomposition\tests
\.venv\Lib\site-packages\sklearn\cross_decomposition\__pycache__
\.venv\Lib\site-packages\sklearn\cross_decomposition\tests\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\data
\.venv\Lib\site-packages\sklearn\datasets\descr
\.venv\Lib\site-packages\sklearn\datasets\images
\.venv\Lib\site-packages\sklearn\datasets\tests
\.venv\Lib\site-packages\sklearn\datasets\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\data\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\descr\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\images\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data
\.venv\Lib\site-packages\sklearn\datasets\tests\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml
\.venv\Lib\site-packages\sklearn\datasets\tests\data\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1119
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1590
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_2
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_292
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_3
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40589
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40675
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40945
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40966
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_42074
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_42585
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_561
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_61
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_62
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1119\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_1590\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_2\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_292\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_3\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40589\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40675\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40945\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_40966\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_42074\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_42585\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_561\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_61\__pycache__
\.venv\Lib\site-packages\sklearn\datasets\tests\data\openml\id_62\__pycache__
\.venv\Lib\site-packages\sklearn\decomposition\tests
\.venv\Lib\site-packages\sklearn\decomposition\__pycache__
\.venv\Lib\site-packages\sklearn\decomposition\tests\__pycache__
\.venv\Lib\site-packages\sklearn\ensemble\tests
\.venv\Lib\site-packages\sklearn\ensemble\_hist_gradient_boosting
\.venv\Lib\site-packages\sklearn\ensemble\__pycache__
\.venv\Lib\site-packages\sklearn\ensemble\tests\__pycache__
\.venv\Lib\site-packages\sklearn\ensemble\_hist_gradient_boosting\tests
\.venv\Lib\site-packages\sklearn\ensemble\_hist_gradient_boosting\__pycache__
\.venv\Lib\site-packages\sklearn\ensemble\_hist_gradient_boosting\tests\__pycache__
\.venv\Lib\site-packages\sklearn\experimental\tests
\.venv\Lib\site-packages\sklearn\experimental\__pycache__
\.venv\Lib\site-packages\sklearn\experimental\tests\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat
\.venv\Lib\site-packages\sklearn\externals\array_api_extra
\.venv\Lib\site-packages\sklearn\externals\_numpydoc
\.venv\Lib\site-packages\sklearn\externals\_packaging
\.venv\Lib\site-packages\sklearn\externals\_scipy
\.venv\Lib\site-packages\sklearn\externals\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\common
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\cupy
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\dask
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\numpy
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\torch
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\common\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\cupy\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\dask\array
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\dask\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\dask\array\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\numpy\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_compat\torch\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\testing
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\_agnostic
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\_lib
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\testing\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\_agnostic\__pycache__
\.venv\Lib\site-packages\sklearn\externals\array_api_extra\_lib\__pycache__
\.venv\Lib\site-packages\sklearn\externals\_numpydoc\__pycache__
\.venv\Lib\site-packages\sklearn\externals\_packaging\__pycache__
\.venv\Lib\site-packages\sklearn\externals\_scipy\sparse
\.venv\Lib\site-packages\sklearn\externals\_scipy\__pycache__
\.venv\Lib\site-packages\sklearn\externals\_scipy\sparse\csgraph
\.venv\Lib\site-packages\sklearn\externals\_scipy\sparse\__pycache__
\.venv\Lib\site-packages\sklearn\externals\_scipy\sparse\csgraph\__pycache__
\.venv\Lib\site-packages\sklearn\feature_extraction\tests
\.venv\Lib\site-packages\sklearn\feature_extraction\__pycache__
\.venv\Lib\site-packages\sklearn\feature_extraction\tests\__pycache__
\.venv\Lib\site-packages\sklearn\feature_selection\tests
\.venv\Lib\site-packages\sklearn\feature_selection\__pycache__
\.venv\Lib\site-packages\sklearn\feature_selection\tests\__pycache__
\.venv\Lib\site-packages\sklearn\frozen\tests
\.venv\Lib\site-packages\sklearn\frozen\__pycache__
\.venv\Lib\site-packages\sklearn\frozen\tests\__pycache__
\.venv\Lib\site-packages\sklearn\gaussian_process\tests
\.venv\Lib\site-packages\sklearn\gaussian_process\__pycache__
\.venv\Lib\site-packages\sklearn\gaussian_process\tests\__pycache__
\.venv\Lib\site-packages\sklearn\impute\tests
\.venv\Lib\site-packages\sklearn\impute\__pycache__
\.venv\Lib\site-packages\sklearn\impute\tests\__pycache__
\.venv\Lib\site-packages\sklearn\inspection\tests
\.venv\Lib\site-packages\sklearn\inspection\_plot
\.venv\Lib\site-packages\sklearn\inspection\__pycache__
\.venv\Lib\site-packages\sklearn\inspection\tests\__pycache__
\.venv\Lib\site-packages\sklearn\inspection\_plot\tests
\.venv\Lib\site-packages\sklearn\inspection\_plot\__pycache__
\.venv\Lib\site-packages\sklearn\inspection\_plot\tests\__pycache__
\.venv\Lib\site-packages\sklearn\linear_model\tests
\.venv\Lib\site-packages\sklearn\linear_model\_glm
\.venv\Lib\site-packages\sklearn\linear_model\__pycache__
\.venv\Lib\site-packages\sklearn\linear_model\tests\__pycache__
\.venv\Lib\site-packages\sklearn\linear_model\_glm\tests
\.venv\Lib\site-packages\sklearn\linear_model\_glm\__pycache__
\.venv\Lib\site-packages\sklearn\linear_model\_glm\tests\__pycache__
\.venv\Lib\site-packages\sklearn\manifold\tests
\.venv\Lib\site-packages\sklearn\manifold\__pycache__
\.venv\Lib\site-packages\sklearn\manifold\tests\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\cluster
\.venv\Lib\site-packages\sklearn\metrics\tests
\.venv\Lib\site-packages\sklearn\metrics\_pairwise_distances_reduction
\.venv\Lib\site-packages\sklearn\metrics\_plot
\.venv\Lib\site-packages\sklearn\metrics\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\cluster\tests
\.venv\Lib\site-packages\sklearn\metrics\cluster\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\cluster\tests\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\tests\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\_pairwise_distances_reduction\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\_plot\tests
\.venv\Lib\site-packages\sklearn\metrics\_plot\__pycache__
\.venv\Lib\site-packages\sklearn\metrics\_plot\tests\__pycache__
\.venv\Lib\site-packages\sklearn\mixture\tests
\.venv\Lib\site-packages\sklearn\mixture\__pycache__
\.venv\Lib\site-packages\sklearn\mixture\tests\__pycache__
\.venv\Lib\site-packages\sklearn\model_selection\tests
\.venv\Lib\site-packages\sklearn\model_selection\__pycache__
\.venv\Lib\site-packages\sklearn\model_selection\tests\__pycache__
\.venv\Lib\site-packages\sklearn\neighbors\tests
\.venv\Lib\site-packages\sklearn\neighbors\__pycache__
\.venv\Lib\site-packages\sklearn\neighbors\tests\__pycache__
\.venv\Lib\site-packages\sklearn\neural_network\tests
\.venv\Lib\site-packages\sklearn\neural_network\__pycache__
\.venv\Lib\site-packages\sklearn\neural_network\tests\__pycache__
\.venv\Lib\site-packages\sklearn\preprocessing\tests
\.venv\Lib\site-packages\sklearn\preprocessing\__pycache__
\.venv\Lib\site-packages\sklearn\preprocessing\tests\__pycache__
\.venv\Lib\site-packages\sklearn\semi_supervised\tests
\.venv\Lib\site-packages\sklearn\semi_supervised\__pycache__
\.venv\Lib\site-packages\sklearn\semi_supervised\tests\__pycache__
\.venv\Lib\site-packages\sklearn\svm\src
\.venv\Lib\site-packages\sklearn\svm\tests
\.venv\Lib\site-packages\sklearn\svm\__pycache__
\.venv\Lib\site-packages\sklearn\svm\src\liblinear
\.venv\Lib\site-packages\sklearn\svm\src\libsvm
\.venv\Lib\site-packages\sklearn\svm\src\newrand
\.venv\Lib\site-packages\sklearn\svm\tests\__pycache__
\.venv\Lib\site-packages\sklearn\tests\__pycache__
\.venv\Lib\site-packages\sklearn\tree\tests
\.venv\Lib\site-packages\sklearn\tree\__pycache__
\.venv\Lib\site-packages\sklearn\tree\tests\__pycache__
\.venv\Lib\site-packages\sklearn\utils\src
\.venv\Lib\site-packages\sklearn\utils\tests
\.venv\Lib\site-packages\sklearn\utils\_repr_html
\.venv\Lib\site-packages\sklearn\utils\_test_common
\.venv\Lib\site-packages\sklearn\utils\__pycache__
\.venv\Lib\site-packages\sklearn\utils\tests\__pycache__
\.venv\Lib\site-packages\sklearn\utils\_repr_html\tests
\.venv\Lib\site-packages\sklearn\utils\_repr_html\__pycache__
\.venv\Lib\site-packages\sklearn\utils\_repr_html\tests\__pycache__
\.venv\Lib\site-packages\sklearn\utils\_test_common\__pycache__
\.venv\Lib\site-packages\sklearn\_build_utils\__pycache__
\.venv\Lib\site-packages\sklearn\_loss\tests
\.venv\Lib\site-packages\sklearn\_loss\__pycache__
\.venv\Lib\site-packages\sklearn\_loss\tests\__pycache__
\.venv\Lib\site-packages\sklearn\__check_build\__pycache__
\.venv\Lib\site-packages\starlette\middleware
\.venv\Lib\site-packages\starlette\__pycache__
\.venv\Lib\site-packages\starlette\middleware\__pycache__
\.venv\Lib\site-packages\starlette-1.10.0.dist-info\licenses
\.venv\Lib\site-packages\statsmodels\base
\.venv\Lib\site-packages\statsmodels\compat
\.venv\Lib\site-packages\statsmodels\datasets
\.venv\Lib\site-packages\statsmodels\discrete
\.venv\Lib\site-packages\statsmodels\distributions
\.venv\Lib\site-packages\statsmodels\duration
\.venv\Lib\site-packages\statsmodels\emplike
\.venv\Lib\site-packages\statsmodels\formula
\.venv\Lib\site-packages\statsmodels\gam
\.venv\Lib\site-packages\statsmodels\genmod
\.venv\Lib\site-packages\statsmodels\graphics
\.venv\Lib\site-packages\statsmodels\imputation
\.venv\Lib\site-packages\statsmodels\includes
\.venv\Lib\site-packages\statsmodels\iolib
\.venv\Lib\site-packages\statsmodels\miscmodels
\.venv\Lib\site-packages\statsmodels\multivariate
\.venv\Lib\site-packages\statsmodels\nonparametric
\.venv\Lib\site-packages\statsmodels\othermod
\.venv\Lib\site-packages\statsmodels\regression
\.venv\Lib\site-packages\statsmodels\robust
\.venv\Lib\site-packages\statsmodels\sandbox
\.venv\Lib\site-packages\statsmodels\stats
\.venv\Lib\site-packages\statsmodels\tests
\.venv\Lib\site-packages\statsmodels\tools
\.venv\Lib\site-packages\statsmodels\treatment
\.venv\Lib\site-packages\statsmodels\tsa
\.venv\Lib\site-packages\statsmodels\__pycache__
\.venv\Lib\site-packages\statsmodels\base\tests
\.venv\Lib\site-packages\statsmodels\base\__pycache__
\.venv\Lib\site-packages\statsmodels\base\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\compat\tests
\.venv\Lib\site-packages\statsmodels\compat\__pycache__
\.venv\Lib\site-packages\statsmodels\compat\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\anes96
\.venv\Lib\site-packages\statsmodels\datasets\cancer
\.venv\Lib\site-packages\statsmodels\datasets\ccard
\.venv\Lib\site-packages\statsmodels\datasets\china_smoking
\.venv\Lib\site-packages\statsmodels\datasets\co2
\.venv\Lib\site-packages\statsmodels\datasets\committee
\.venv\Lib\site-packages\statsmodels\datasets\copper
\.venv\Lib\site-packages\statsmodels\datasets\cpunish
\.venv\Lib\site-packages\statsmodels\datasets\danish_data
\.venv\Lib\site-packages\statsmodels\datasets\elec_equip
\.venv\Lib\site-packages\statsmodels\datasets\elnino
\.venv\Lib\site-packages\statsmodels\datasets\engel
\.venv\Lib\site-packages\statsmodels\datasets\fair
\.venv\Lib\site-packages\statsmodels\datasets\fertility
\.venv\Lib\site-packages\statsmodels\datasets\grunfeld
\.venv\Lib\site-packages\statsmodels\datasets\heart
\.venv\Lib\site-packages\statsmodels\datasets\interest_inflation
\.venv\Lib\site-packages\statsmodels\datasets\longley
\.venv\Lib\site-packages\statsmodels\datasets\macrodata
\.venv\Lib\site-packages\statsmodels\datasets\modechoice
\.venv\Lib\site-packages\statsmodels\datasets\nile
\.venv\Lib\site-packages\statsmodels\datasets\randhie
\.venv\Lib\site-packages\statsmodels\datasets\scotland
\.venv\Lib\site-packages\statsmodels\datasets\spector
\.venv\Lib\site-packages\statsmodels\datasets\stackloss
\.venv\Lib\site-packages\statsmodels\datasets\star98
\.venv\Lib\site-packages\statsmodels\datasets\statecrime
\.venv\Lib\site-packages\statsmodels\datasets\strikes
\.venv\Lib\site-packages\statsmodels\datasets\sunspots
\.venv\Lib\site-packages\statsmodels\datasets\tests
\.venv\Lib\site-packages\statsmodels\datasets\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\anes96\src
\.venv\Lib\site-packages\statsmodels\datasets\anes96\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\cancer\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\ccard\src
\.venv\Lib\site-packages\statsmodels\datasets\ccard\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\china_smoking\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\co2\src
\.venv\Lib\site-packages\statsmodels\datasets\co2\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\committee\src
\.venv\Lib\site-packages\statsmodels\datasets\committee\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\copper\src
\.venv\Lib\site-packages\statsmodels\datasets\copper\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\cpunish\src
\.venv\Lib\site-packages\statsmodels\datasets\cpunish\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\danish_data\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\elec_equip\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\elnino\src
\.venv\Lib\site-packages\statsmodels\datasets\elnino\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\engel\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\fair\src
\.venv\Lib\site-packages\statsmodels\datasets\fair\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\fertility\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\grunfeld\src
\.venv\Lib\site-packages\statsmodels\datasets\grunfeld\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\heart\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\interest_inflation\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\longley\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\macrodata\src
\.venv\Lib\site-packages\statsmodels\datasets\macrodata\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\macrodata\src\macrodata.xls
\.venv\Lib\site-packages\statsmodels\datasets\modechoice\src
\.venv\Lib\site-packages\statsmodels\datasets\modechoice\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\nile\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\randhie\src
\.venv\Lib\site-packages\statsmodels\datasets\randhie\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\scotland\src
\.venv\Lib\site-packages\statsmodels\datasets\scotland\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\spector\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\stackloss\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\star98\src
\.venv\Lib\site-packages\statsmodels\datasets\star98\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\statecrime\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\strikes\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\sunspots\src
\.venv\Lib\site-packages\statsmodels\datasets\sunspots\__pycache__
\.venv\Lib\site-packages\statsmodels\datasets\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\discrete\tests
\.venv\Lib\site-packages\statsmodels\discrete\__pycache__
\.venv\Lib\site-packages\statsmodels\discrete\tests\results
\.venv\Lib\site-packages\statsmodels\discrete\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\discrete\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\distributions\copula
\.venv\Lib\site-packages\statsmodels\distributions\tests
\.venv\Lib\site-packages\statsmodels\distributions\__pycache__
\.venv\Lib\site-packages\statsmodels\distributions\copula\tests
\.venv\Lib\site-packages\statsmodels\distributions\copula\__pycache__
\.venv\Lib\site-packages\statsmodels\distributions\copula\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\distributions\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\duration\tests
\.venv\Lib\site-packages\statsmodels\duration\__pycache__
\.venv\Lib\site-packages\statsmodels\duration\tests\results
\.venv\Lib\site-packages\statsmodels\duration\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\duration\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\emplike\tests
\.venv\Lib\site-packages\statsmodels\emplike\__pycache__
\.venv\Lib\site-packages\statsmodels\emplike\tests\results
\.venv\Lib\site-packages\statsmodels\emplike\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\emplike\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\formula\tests
\.venv\Lib\site-packages\statsmodels\formula\__pycache__
\.venv\Lib\site-packages\statsmodels\formula\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\gam\gam_cross_validation
\.venv\Lib\site-packages\statsmodels\gam\tests
\.venv\Lib\site-packages\statsmodels\gam\__pycache__
\.venv\Lib\site-packages\statsmodels\gam\gam_cross_validation\__pycache__
\.venv\Lib\site-packages\statsmodels\gam\tests\results
\.venv\Lib\site-packages\statsmodels\gam\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\gam\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\genmod\families
\.venv\Lib\site-packages\statsmodels\genmod\tests
\.venv\Lib\site-packages\statsmodels\genmod\__pycache__
\.venv\Lib\site-packages\statsmodels\genmod\families\tests
\.venv\Lib\site-packages\statsmodels\genmod\families\__pycache__
\.venv\Lib\site-packages\statsmodels\genmod\families\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\genmod\tests\results
\.venv\Lib\site-packages\statsmodels\genmod\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\genmod\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\graphics\tests
\.venv\Lib\site-packages\statsmodels\graphics\__pycache__
\.venv\Lib\site-packages\statsmodels\graphics\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\imputation\tests
\.venv\Lib\site-packages\statsmodels\imputation\__pycache__
\.venv\Lib\site-packages\statsmodels\imputation\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\includes\__pycache__
\.venv\Lib\site-packages\statsmodels\iolib\tests
\.venv\Lib\site-packages\statsmodels\iolib\__pycache__
\.venv\Lib\site-packages\statsmodels\iolib\tests\results
\.venv\Lib\site-packages\statsmodels\iolib\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\iolib\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\miscmodels\tests
\.venv\Lib\site-packages\statsmodels\miscmodels\__pycache__
\.venv\Lib\site-packages\statsmodels\miscmodels\tests\results
\.venv\Lib\site-packages\statsmodels\miscmodels\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\miscmodels\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\multivariate\factor_rotation
\.venv\Lib\site-packages\statsmodels\multivariate\tests
\.venv\Lib\site-packages\statsmodels\multivariate\__pycache__
\.venv\Lib\site-packages\statsmodels\multivariate\factor_rotation\tests
\.venv\Lib\site-packages\statsmodels\multivariate\factor_rotation\__pycache__
\.venv\Lib\site-packages\statsmodels\multivariate\factor_rotation\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\multivariate\tests\results
\.venv\Lib\site-packages\statsmodels\multivariate\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\multivariate\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\nonparametric\tests
\.venv\Lib\site-packages\statsmodels\nonparametric\__pycache__
\.venv\Lib\site-packages\statsmodels\nonparametric\tests\results
\.venv\Lib\site-packages\statsmodels\nonparametric\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\nonparametric\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\othermod\tests
\.venv\Lib\site-packages\statsmodels\othermod\__pycache__
\.venv\Lib\site-packages\statsmodels\othermod\tests\results
\.venv\Lib\site-packages\statsmodels\othermod\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\othermod\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\regression\tests
\.venv\Lib\site-packages\statsmodels\regression\__pycache__
\.venv\Lib\site-packages\statsmodels\regression\tests\results
\.venv\Lib\site-packages\statsmodels\regression\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\regression\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\robust\tests
\.venv\Lib\site-packages\statsmodels\robust\__pycache__
\.venv\Lib\site-packages\statsmodels\robust\tests\results
\.venv\Lib\site-packages\statsmodels\robust\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\robust\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\distributions
\.venv\Lib\site-packages\statsmodels\sandbox\nonparametric
\.venv\Lib\site-packages\statsmodels\sandbox\panel
\.venv\Lib\site-packages\statsmodels\sandbox\regression
\.venv\Lib\site-packages\statsmodels\sandbox\stats
\.venv\Lib\site-packages\statsmodels\sandbox\tests
\.venv\Lib\site-packages\statsmodels\sandbox\tools
\.venv\Lib\site-packages\statsmodels\sandbox\tsa
\.venv\Lib\site-packages\statsmodels\sandbox\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\distributions\tests
\.venv\Lib\site-packages\statsmodels\sandbox\distributions\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\distributions\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\nonparametric\tests
\.venv\Lib\site-packages\statsmodels\sandbox\nonparametric\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\nonparametric\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\panel\tests
\.venv\Lib\site-packages\statsmodels\sandbox\panel\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\panel\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\regression\tests
\.venv\Lib\site-packages\statsmodels\sandbox\regression\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\regression\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\stats\tests
\.venv\Lib\site-packages\statsmodels\sandbox\stats\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\stats\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\tools\tests
\.venv\Lib\site-packages\statsmodels\sandbox\tools\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\tools\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\tsa\tests
\.venv\Lib\site-packages\statsmodels\sandbox\tsa\__pycache__
\.venv\Lib\site-packages\statsmodels\sandbox\tsa\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\stats\libqsturng
\.venv\Lib\site-packages\statsmodels\stats\tests
\.venv\Lib\site-packages\statsmodels\stats\__pycache__
\.venv\Lib\site-packages\statsmodels\stats\libqsturng\tests
\.venv\Lib\site-packages\statsmodels\stats\libqsturng\__pycache__
\.venv\Lib\site-packages\statsmodels\stats\libqsturng\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\stats\tests\results
\.venv\Lib\site-packages\statsmodels\stats\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\stats\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tools\tests
\.venv\Lib\site-packages\statsmodels\tools\validation
\.venv\Lib\site-packages\statsmodels\tools\__pycache__
\.venv\Lib\site-packages\statsmodels\tools\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tools\validation\tests
\.venv\Lib\site-packages\statsmodels\tools\validation\__pycache__
\.venv\Lib\site-packages\statsmodels\tools\validation\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\treatment\tests
\.venv\Lib\site-packages\statsmodels\treatment\__pycache__
\.venv\Lib\site-packages\statsmodels\treatment\tests\results
\.venv\Lib\site-packages\statsmodels\treatment\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\treatment\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\ardl
\.venv\Lib\site-packages\statsmodels\tsa\arima
\.venv\Lib\site-packages\statsmodels\tsa\base
\.venv\Lib\site-packages\statsmodels\tsa\exponential_smoothing
\.venv\Lib\site-packages\statsmodels\tsa\filters
\.venv\Lib\site-packages\statsmodels\tsa\forecasting
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters
\.venv\Lib\site-packages\statsmodels\tsa\innovations
\.venv\Lib\site-packages\statsmodels\tsa\interp
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching
\.venv\Lib\site-packages\statsmodels\tsa\seasonal
\.venv\Lib\site-packages\statsmodels\tsa\statespace
\.venv\Lib\site-packages\statsmodels\tsa\stattools
\.venv\Lib\site-packages\statsmodels\tsa\stl
\.venv\Lib\site-packages\statsmodels\tsa\tests
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar
\.venv\Lib\site-packages\statsmodels\tsa\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\ardl\tests
\.venv\Lib\site-packages\statsmodels\tsa\ardl\_pss_critical_values
\.venv\Lib\site-packages\statsmodels\tsa\ardl\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\ardl\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\ardl\_pss_critical_values\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets
\.venv\Lib\site-packages\statsmodels\tsa\arima\estimators
\.venv\Lib\site-packages\statsmodels\tsa\arima\tests
\.venv\Lib\site-packages\statsmodels\tsa\arima\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets\brockwell_davis_2002
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets\brockwell_davis_2002\data
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets\brockwell_davis_2002\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\datasets\brockwell_davis_2002\data\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\estimators\tests
\.venv\Lib\site-packages\statsmodels\tsa\arima\estimators\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\estimators\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\arima\estimators\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\arima\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\base\tests
\.venv\Lib\site-packages\statsmodels\tsa\base\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\base\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\exponential_smoothing\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\filters\tests
\.venv\Lib\site-packages\statsmodels\tsa\filters\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\filters\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\filters\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\filters\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\forecasting\tests
\.venv\Lib\site-packages\statsmodels\tsa\forecasting\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\forecasting\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters\tests
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\holtwinters\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\innovations\tests
\.venv\Lib\site-packages\statsmodels\tsa\innovations\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\innovations\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\interp\tests
\.venv\Lib\site-packages\statsmodels\tsa\interp\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\interp\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching\tests
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\regime_switching\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\seasonal\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests
\.venv\Lib\site-packages\statsmodels\tsa\statespace\_filters
\.venv\Lib\site-packages\statsmodels\tsa\statespace\_smoothers
\.venv\Lib\site-packages\statsmodels\tsa\statespace\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\data
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\functions
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\data\US
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\data\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\data\US\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\tests\results\frbny_nowcast\Nowcasting\functions\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\_filters\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\statespace\_smoothers\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\stattools\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\stl\tests
\.venv\Lib\site-packages\statsmodels\tsa\stl\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\stl\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\stl\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\stl\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\JMulTi_results
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\Matlab_results
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\results
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\JMulTi_results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\Matlab_results\__pycache__
\.venv\Lib\site-packages\statsmodels\tsa\vector_ar\tests\results\__pycache__
\.venv\Lib\site-packages\statsmodels-0.15.0.dist-info\licenses
\.venv\Lib\site-packages\threadpoolctl-3.8.0.dist-info\licenses
\.venv\Lib\site-packages\typing_extensions-4.16.0.dist-info\licenses
\.venv\Lib\site-packages\typing_inspection\__pycache__
\.venv\Lib\site-packages\typing_inspection-0.4.5.dist-info\licenses
\.venv\Lib\site-packages\tzdata\zoneinfo
\.venv\Lib\site-packages\tzdata\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Africa
\.venv\Lib\site-packages\tzdata\zoneinfo\America
\.venv\Lib\site-packages\tzdata\zoneinfo\Antarctica
\.venv\Lib\site-packages\tzdata\zoneinfo\Arctic
\.venv\Lib\site-packages\tzdata\zoneinfo\Asia
\.venv\Lib\site-packages\tzdata\zoneinfo\Atlantic
\.venv\Lib\site-packages\tzdata\zoneinfo\Australia
\.venv\Lib\site-packages\tzdata\zoneinfo\Brazil
\.venv\Lib\site-packages\tzdata\zoneinfo\Canada
\.venv\Lib\site-packages\tzdata\zoneinfo\Chile
\.venv\Lib\site-packages\tzdata\zoneinfo\Etc
\.venv\Lib\site-packages\tzdata\zoneinfo\Europe
\.venv\Lib\site-packages\tzdata\zoneinfo\Indian
\.venv\Lib\site-packages\tzdata\zoneinfo\Mexico
\.venv\Lib\site-packages\tzdata\zoneinfo\Pacific
\.venv\Lib\site-packages\tzdata\zoneinfo\US
\.venv\Lib\site-packages\tzdata\zoneinfo\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Africa\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Argentina
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Indiana
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Kentucky
\.venv\Lib\site-packages\tzdata\zoneinfo\America\North_Dakota
\.venv\Lib\site-packages\tzdata\zoneinfo\America\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Argentina\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Indiana\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\America\Kentucky\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\America\North_Dakota\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Antarctica\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Arctic\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Asia\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Atlantic\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Australia\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Brazil\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Canada\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Chile\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Etc\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Europe\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Indian\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Mexico\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\Pacific\__pycache__
\.venv\Lib\site-packages\tzdata\zoneinfo\US\__pycache__
\.venv\Lib\site-packages\tzdata-2026.6.dist-info\licenses
\.venv\Lib\site-packages\tzdata-2026.6.dist-info\licenses\licenses
\.venv\Lib\site-packages\uvicorn\lifespan
\.venv\Lib\site-packages\uvicorn\loops
\.venv\Lib\site-packages\uvicorn\middleware
\.venv\Lib\site-packages\uvicorn\protocols
\.venv\Lib\site-packages\uvicorn\supervisors
\.venv\Lib\site-packages\uvicorn\__pycache__
\.venv\Lib\site-packages\uvicorn\lifespan\__pycache__
\.venv\Lib\site-packages\uvicorn\loops\__pycache__
\.venv\Lib\site-packages\uvicorn\middleware\__pycache__
\.venv\Lib\site-packages\uvicorn\protocols\http
\.venv\Lib\site-packages\uvicorn\protocols\websockets
\.venv\Lib\site-packages\uvicorn\protocols\__pycache__
\.venv\Lib\site-packages\uvicorn\protocols\http\__pycache__
\.venv\Lib\site-packages\uvicorn\protocols\websockets\__pycache__
\.venv\Lib\site-packages\uvicorn\supervisors\__pycache__
\.venv\Lib\site-packages\uvicorn-0.56.0.dist-info\licenses
\.venv\Lib\site-packages\win32_setctime\__pycache__
\.venv\Lib\site-packages\win32_setctime-1.2.1.dist-info\licenses
\.venv\Lib\site-packages\wrapt\__pycache__
\.venv\Lib\site-packages\wrapt-2.5.2.dist-info\licenses
\.venv\Lib\site-packages\xlsxwriter\__pycache__
\.venv\Lib\site-packages\xlsxwriter-3.3.5.dist-info\licenses
\.venv\Scripts\__pycache__
\backend\src
\backend\__pycache__
\backend\src\agents
\backend\src\config
\backend\src\engines
\backend\src\models
\backend\src\routers
\backend\src\services
\backend\src\utils
\backend\src\config\__pycache__
\backend\src\engines\__pycache__
\backend\src\routers\__pycache__
\backend\src\services\__pycache__
\frontend\public
\frontend\src
\frontend\src\api
\frontend\src\assets
\frontend\src\components
\frontend\src\data
\frontend\src\hooks
\frontend\src\layouts
\frontend\src\pages
\frontend\src\routes
\frontend\src\theme
\frontend\src\types


1. Executive Summary 

Business Challenge 

Macro Economic Variable (MEV) selection is one of the most critical and subjective activities within IFRS 9 model development. 

Current challenges include: 

Manual analysis using Excel and Python scripts 

Dependency on analyst expertise 

Inconsistent variable selection approaches 

Limited documentation and auditability 

Difficulty explaining decisions to validators and regulators 

Long model development cycles 

A typical model developer runs Pearson Correlation analysis and manually interprets outputs to select variables such as: 

GDP Growth 

Inflation 

Unemployment 

House Price Index 

Interest Rates 

This process becomes increasingly complex when multiple economic variables and longer historical time-series datasets are involved. 

 

2. Proposed Solution 

Vision 

Create an AI-Agent driven framework capable of: 

Collecting macroeconomic data 

Validating data quality 

Running statistical and ML-based analyses 

Evaluating economic plausibility 

Producing explainable recommendations 

Generating complete audit documentation 

The end objective is not to replace the model developer but to augment decision-making with evidence-based recommendations. 

 

3. Business Objectives 

Objective 

Expected Benefit 

Reduce Analyst Effort 

60–70% reduction 

Standardize MEV Selection 

Consistent methodology 

Increase Explainability 

Stronger validation support 

Improve Governance 

Full audit trail 

Accelerate Model Development 

Faster implementation 

Improve Regulatory Readiness 

Better documentation 

 

4. End-to-End Architecture 

Portfolio Data 

+ 

Macroeconomic Data 

│ 

▼ 

Data Ingestion Agent 

│ 

▼ 

Data Quality Agent 

│ 

▼ 

Feature Engineering Agent 

│ 

▼ 

Statistical Analysis Agent 

│ 

▼ 

Machine Learning Selection Agent 

│ 

▼ 

Economic Plausibility Agent 

│ 

▼ 

Consensus Ranking Agent 

│ 

▼ 

LLM Reasoning Agent 

│ 

▼ 

Governance & Documentation Agent 

│ 

▼ 

Final Recommendation Pack 

The core agent chain follows the documented architecture of ingestion, quality validation, analytics, reasoning, governance, and final recommendation. 

 

5. Data Ingestion Agent 

Purpose 

Acquire macroeconomic datasets from multiple sources. 

Supported Sources 

Automated Sources 

RBI Data Portal 

FRED 

IMF 

World Bank 

OECD 

Government Statistics Portals 

Manual Sources 

Excel 

CSV 

SharePoint 

Data Lake 

SQL Database 

 

Key Activities 

Source Validation 

Checks: 

Connectivity 

File structure 

Mandatory columns 

Standardization 

All datasets converted to: 

Column 

Date 

Variable Name 

Value 

Frequency 

Source System 

Output 

Clean standardized datasets ready for downstream processing. 

 

6. Data Quality Agent 

Purpose 

Ensure statistical integrity before model execution. 

 

Validation Rules 

Completeness 

Null values 

Missing periods 

Missing variables 

Accuracy 

Invalid values 

Outlier detection 

Threshold violations 

Consistency 

Duplicate records 

Frequency mismatches 

Temporal gaps 

Structure 

Data type checks 

Format validation 

 

Human-in-the-Loop Workflow 

When issues are detected: 

Issue Detected 

↓ 

DQ Report Generated 

↓ 

User Review 

↓ 

Approval 

Supported remediation methods: 

Mean Imputation 

Median Imputation 

Forward Fill 

Backward Fill 

Interpolation 

Business Rule Based Repair 

All activities are logged. 

 

7. Feature Engineering Agent 

Purpose 

Prepare variables for advanced analysis. 

 

Prerequisite 

Inter-correlation analysis between MEVs. 

 

Lag Discovery 

Creates multiple lagged versions: 

GDP 

GDP_T-3 

GDP_T-6 

GDP_T-9 

GDP_T-12 

Similarly: 

CPI 

Inflation 

Repo Rate 

HPI 

Unemployment 

 

Derived Variables 

Creates: 

Percentage Change 

MoM 

QoQ 

YoY 

Rolling Statistics 

Rolling Mean 

Rolling Volatility 

Moving Average 

Transformations 

Scaling 

Standardization 

Differencing 

 

8. Statistical Analysis Agent 

Purpose 

Identify statistical relationships between portfolio performance and macroeconomic variables. 

The documented framework already includes Pearson, Spearman, Mutual Information, and Granger Causality techniques. 

 

Pearson Correlation 

Measures: 

Linear Relationship 

Example: 

Unemployment vs Default Rate 

Output: 

Correlation = 0.81 

 

Spearman Correlation 

Measures: 

Monotonic Relationship 

Useful where relationships are non-linear. 

 

Mutual Information 

Measures: 

Non-linear Dependency 

Captures hidden interactions missed by Pearson. 

 

Granger Causality 

Measures: 

Predictive Capability 

Answers: 

Can unemployment predict defaults? 

 

Additional Recommended Tests 

VIF 

Identifies: 

Multicollinearity 

Stability Analysis 

Measures: 

Rolling Correlation 

Time Stability 

 

9. Machine Learning Selection Agent 

Purpose 

Assess predictive importance of variables. 

The architecture includes Random Forest, LASSO, XGBoost, and SHAP methodologies. 

 

Random Forest 

Provides: 

Variable importance 

Feature ranking 

 

LASSO Regression 

Provides: 

Variable elimination 

Sparse feature selection 

 

XGBoost 

Captures: 

Complex interactions 

Non-linear behavior 

 

SHAP Analysis 

Provides: 

Local explainability 

Global explainability 

Business interpretation 

 

10. Economic Plausibility Agent 

Purpose 

Validate business logic behind model findings. 

Statistically significant variables are not always economically meaningful. 

 

Validation Checks 

Economic Relationship Validation 

Example: 

Condition 

Expected Behaviour 

Unemployment ↑ 

Default Rate ↑ 

HPI ↑ 

Default Rate ↓ 

Inflation ↑ 

Affordability ↓ 

 

Knowledge Sources 

Regulatory guidance 

Economic research papers 

Existing portfolio experience 

Internal model documents 

 

Agent Output 

Variable 

Economically Plausible 

Unemployment 

Yes 

CPI 

Yes 

Gold Price 

Review Required 

 

11. Consensus Ranking Agent 

Purpose 

Create a unified ranking from multiple techniques. 

 

Weighting Framework 

Technique 

Weight 

Pearson 

10% 

Spearman 

10% 

Mutual Information 

15% 

Granger 

20% 

LASSO 

15% 

RF 

10% 

XGBoost 

10% 

SHAP 

10% 

 

Example Output 

Variable 

Score 

Unemployment 

95 

HPI 

89 

Repo Rate 

84 

Inflation 

78 

 

12. LLM Reasoning Agent 

Purpose 

Transform technical outputs into business recommendations. 

The documented architecture includes an LLM Reasoning Agent that interprets results from the analytical stages. 

 

Inputs 

{ 

"Pearson": {}, 

"Spearman": {}, 

"Granger": {}, 

"LASSO": {}, 

"SHAP": {} 

} 

 

Outputs 

Recommendation 

Example: 

Unemployment was identified as the strongest candidate variable due to consistent selection across Pearson, Granger, SHAP and LASSO methods. 

 

Risks 

Example: 

House Price Index demonstrates predictive value, but limited historical depth introduces stability concerns. 

 

Documentation Narrative 

Automatically generates: 

Methodology 

Assumptions 

Selection rationale 

 

13. Governance & Documentation Agent 

Purpose 

Support Model Risk Management (MRM). 

The architecture explicitly identifies a Governance and Documentation Agent as part of the final control layer. 

 

Generated Deliverables 

Model Development Report 

Contains: 

Selected variables 

Analytical evidence 

Assumptions 

 

Audit Pack 

Contains: 

Data Quality Logs 

User decisions 

Remediation history 

 

Validation Pack 

Contains: 

Sensitivity analysis 

Stability results 

Model evidence 

 

Executive Summary 

One-page management report. 

 

14. Technology Architecture 

Front End 

React 

 

AI Orchestration 

Azure AI Foundry Agents 

LangGraph 

Semantic Kernel 

 

LLM Layer 

Azure OpenAI GPT-5 

Azure OpenAI GPT-4o 

 

Statistical Layer 

Python 

Pandas 

NumPy 

SciPy 

StatsModels 

SHAP 

XGBoost 

Scikit-Learn 

 

Storage Layer 

Azure Data Lake 

Databricks 

SQL Server 

Snowflake 

 

Governance Layer 

MLflow 

Microsoft Purview 

Azure Monitor 

Azure Key Vault 

 

15. Security, Risk & Compliance 

Key Controls 

Access Controls 

RBAC 

Azure Entra ID Integration 

Data Protection 

Encryption at rest 

Encryption in transit 

Model Governance 

Version Control 

Audit Trail 

Approval Workflow 

AI Controls 

Grounded Prompting 

Hallucination Monitoring 

Human Approval Gate 

 

16. Implementation Roadmap 

Phase 1 (4 Weeks) 

Foundation 

Data Ingestion 

Data Quality Agent 

UI Development 

 

Phase 2 (4 Weeks) 

Analytics Layer 

Pearson 

Spearman 

Granger 

Mutual Information 

 

Phase 3 (4 Weeks) 

Advanced Analytics 

LASSO 

Random Forest 

XGBoost 

SHAP 

 

Phase 4 (4 Weeks) 

GenAI Enablement 

Reasoning Agent 

Documentation Agent 

Governance Layer 

 

17. Expected Business Outcomes 

The solution is expected to deliver reduced analyst effort, consistent MEV selection, explainability, auditability, faster model development, and stronger governance outcomes. 

Quantitative Benefits 

KPI 

Improvement 

MEV Selection Time 

60-70% Reduction 

Documentation Effort 

80% Reduction 

Audit Readiness 

Significant Improvement 

Validation Support Effort 

50% Reduction 

Model Development Cycle 

30-40% Faster 

Conclusion 

This solution evolves MEV selection from a single-technique correlation exercise into an enterprise-grade, AI-assisted model development capability. By combining statistical analysis, machine learning, human-in-the-loop governance, and LLM-based reasoning, the framework delivers a transparent, explainable, and regulator-friendly process for IFRS 9 Retail Home Loan portfolios while maintaining full auditability and model risk governance. 

Executive Summary 

Current vs Future State 

Detailed Agent Architecture Diagram 

Agent Interaction Sequence Diagram 

Azure AI Foundry Architecture 

LangGraph Workflow 

Technology Stack Diagram 

Security Architecture 

Governance Framework 

Human-in-the-Loop Design 

RACI Matrix 

NFRs 

Implementation Roadmap 

ROI Analysis 

Risks & Mitigations 

Appendix with Statistical Methodologies 

This would be closer to a consulting-grade solution design document. 

