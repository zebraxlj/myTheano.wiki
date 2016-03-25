    sudo apt-get install gfortran
    sudo apt-get install python-numpy python-scipy python-dev python-pip python-nose g++ 
    sudo pip install --upgrade numpy
    sudo pip install --upgrade scipy

NumPy (~30s): `python -c "import numpy; numpy.test()"`

SciPy (~3m): `python -c "import scipy; scipy.test()"`

    # remove openblas if you installed it
    sudo apt-get remove libopenblas-base
    # Download the development version of OpenBLAS
    git clone git://github.com/xianyi/OpenBLAS
    cd OpenBLAS
    make FC=gfortran
    sudo make PREFIX=/usr/local/ install
    # Tell Theano to use OpenBLAS.
    # This works only for the current user.
    # Each Theano user on that computer should run that line.
    echo -e "\n[blas]\nldflags = -lopenblas\n" >> ~/.theanorc

    sudo apt-get install python-dev python-pip python-nose g++ libopenblas-dev git
    sudo pip install Theano

Theano (~2.5h): \n
`python -c "import theano; theano.test()"`
