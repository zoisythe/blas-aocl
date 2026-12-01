pkgbase=blas-aocl
pkgname=(blas-aocl-gcc blas64-aocl-gcc blas-aocl-aocc blas64-aocl-aocc)
pkgver=1
pkgrel=2
epoch=1
arch=(x86_64)
pkgdesc="AMD Optimizing CPU Libraries (Provides BLAS/CBLAS/LAPACK/LAPACKE system-wide)"
url="https://developer.amd.com/amd-aocl/"
license=('custom')

package_blas-aocl-gcc() {
    depends=('aocl-gcc>=6.0')
    provides=('blas' 'cblas' 'lapack' 'lapacke')
    conflicts=('blas' 'cblas' 'lapack' 'lapacke')

    install -dm755 "$pkgdir"/usr/lib "$pkgdir"/usr/include
    ln -s /opt/aocl/gcc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libblas.so
    ln -s /opt/aocl/gcc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libblas.so.3
    ln -s /opt/aocl/gcc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas.so
    ln -s /opt/aocl/gcc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas.so.3
    ln -s /opt/aocl/gcc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapack.so
    ln -s /opt/aocl/gcc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapack.so.3
    ln -s /opt/aocl/gcc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapacke.so
    ln -s /opt/aocl/gcc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapacke.so.3
    ln -s /opt/aocl/gcc/MT/include_LP64/cblas.h "$pkgdir"/usr/include/cblas.h
    ln -s /opt/aocl/gcc/MT/include_LP64/cblas.hh "$pkgdir"/usr/include/cblas.hh
    ln -s /opt/aocl/gcc/MT/include_LP64/lapack.h "$pkgdir"/usr/include/lapack.h
    ln -s /opt/aocl/gcc/MT/include_LP64/lapacke.h "$pkgdir"/usr/include/lapacke.h
    ln -s /opt/aocl/gcc/MT/include_LP64/lapacke_mangling.h "$pkgdir"/usr/include/lapacke_mangling.h
}

package_blas64-aocl-gcc() {
    depends=('aocl-gcc>=6.0')
    provides=('blas64' 'cblas64' 'lapack64' 'lapacke64')
    conflicts=('blas64' 'cblas64' 'lapack64' 'lapacke64')

    install -dm755 "$pkgdir"/usr/lib
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libblas64.so
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libblas64.so.3
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas64.so
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas64.so.3
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapack64.so
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapack64.so.3
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapacke64.so
    ln -s /opt/aocl/gcc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapacke64.so.3
}

package_blas-aocl-aocc() {
    depends=('aocl-aocc>=6.0')
    provides=('blas' 'cblas' 'lapack' 'lapacke')
    conflicts=('blas' 'cblas' 'lapack' 'lapacke')

    install -dm755 "$pkgdir"/usr/lib "$pkgdir"/usr/include
    ln -s /opt/aocl/aocc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libblas.so
    ln -s /opt/aocl/aocc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libblas.so.3
    ln -s /opt/aocl/aocc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas.so
    ln -s /opt/aocl/aocc/MT/lib_LP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas.so.3
    ln -s /opt/aocl/aocc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapack.so
    ln -s /opt/aocl/aocc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapack.so.3
    ln -s /opt/aocl/aocc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapacke.so
    ln -s /opt/aocl/aocc/MT/lib_LP64/libflame.so "$pkgdir"/usr/lib/liblapacke.so.3
    ln -s /opt/aocl/aocc/MT/include_LP64/cblas.h "$pkgdir"/usr/include/cblas.h
    ln -s /opt/aocl/aocc/MT/include_LP64/cblas.hh "$pkgdir"/usr/include/cblas.hh
    ln -s /opt/aocl/aocc/MT/include_LP64/lapack.h "$pkgdir"/usr/include/lapack.h
    ln -s /opt/aocl/aocc/MT/include_LP64/lapacke.h "$pkgdir"/usr/include/lapacke.h
    ln -s /opt/aocl/aocc/MT/include_LP64/lapacke_mangling.h "$pkgdir"/usr/include/lapacke_mangling.h
}

package_blas64-aocl-aocc() {
    depends=('aocl-aocc>=6.0')
    provides=('blas64' 'cblas64' 'lapack64' 'lapacke64')
    conflicts=('blas64' 'cblas64' 'lapack64' 'lapacke64')

    install -dm755 "$pkgdir"/usr/lib
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libblas64.so
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libblas64.so.3
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas64.so
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libblis-mt.so "$pkgdir"/usr/lib/libcblas64.so.3
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapack64.so
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapack64.so.3
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapacke64.so
    ln -s /opt/aocl/aocc/MT/lib_ILP64/libflame.so "$pkgdir"/usr/lib/liblapacke64.so.3
}
