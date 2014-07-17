# LARCmaCS todo

1. **reciever** должен передавать сигнал с обработанным пакетом от SSL Vision (`packetssl`). 

    В идеале сделать через QSharedPointer, т.к. сигнал будут ловить в дальнейшем сразу 2 потока: sceneView и mainAlg.

2. **mainAlg**, slot run() должен получать пакет от **reciever**, преобразовывать матрицы пакета в тип `mxArray`, создавать в Матлабе матрицы **Balls**, **Blues**, **Yellows**.
(старый код находится [здесь](https://github.com/ilyashir/Robofootball/blob/master/rf-client/RfThread.cpp))

3. **mainAlg**, slot run() должен запускать фунцию прописанную в конфиг файле (`fmldata.config.file_of_matlab`). По умолчанию, это функция main.

4. **mainAlg**, slot run() должен получать данные из матрицы Rules.
     
5. **mainAlg**, slot run() должен передавать сигнал **connector** с пакетом для агентов.

6. нужен класс **connector**, работающий в отдельном потоке

P.S. Рабочие изменения по каждому из пунктов можно пул реквестить.

