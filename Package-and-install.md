Package: ../python.exe setup.py sdist bdist_wheel
Add Rep: python.exe" -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*
Rep: https://test.pypi.org/manage/project/connectiondb
References:
	package: https://packaging.python.org/tutorials/packaging-projects/

--package
	H:\TRABALHO\Python\workspace\python\ConnectionDb>"c:\ProgramData\Anaconda3\envs\py35\python.exe" setup.py sdist bdist_wheel

--add to pypi
H:\TRABALHO\Python\workspace\python\ConnectionDb>"c:\ProgramData\Anaconda3\envs\py35\python.exe" -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*

--install on libs of anaconda py
c:\ProgramData\Anaconda3\envs\py35>python.exe -m pip install --index-url https://test.pypi.org/simple/ ConnectionDb
