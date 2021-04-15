Unitary discrete Fourier transform (and related)

This module implements unitary discrete Fourier transform, which is orthonormal.
It is just a thin wrapper around Numpy or pyFFTW (maybe others in the future),
mainly done for my personal usage. They are useful for convolution [1]: they
respect the Perceval equality, the value of the null frequency is equal to ∑ₙ xₙ / √N.

If the pyFFTW module is present, his functions are used.

The transforms are always applied on the last axes for performances (C-order array).
For more flexible usage, you must use the numpy.fft functions directly.

<a name="udft.dftn"></a>
# dftn

```python
dftn(inarray: array, ndim: int = None) -> array
```

ND unitary discrete Fourier transform

### Parameters

inarray : array-like
    The array to transform.

ndim : int, optional
    The `ndim` last axis along which to compute the transform. All
    axes by default.

### Returns

outarray : array-like
    The DFT of `inarray` with same shape.

<a name="udft.idftn"></a>
# idftn

```python
idftn(inarray: array, ndim: int = None) -> array
```

ND unitary inverse discrete Fourier transform

### Parameters

inarray : array-like
    The array to transform.

ndim : int, optional
    The `ndim` last axis along wich to compute the transform. All
    axes by default.

### Returns

outarray : array-like
    The IDFT of `inarray` with same shape.

<a name="udft.rdftn"></a>
# rdftn

```python
rdftn(inarray: array, ndim: int = None) -> array
```

ND real unitary discrete Fourier transform

Consider the Hermitian property of output with real input.

### Parameters

inarray : array-like
    The array of real values to transform.

ndim : int, optional
    The `ndim` last axis along which to compute the transform. All
    axes by default.

### Returns

outarray : array-like
    The real DFT of `inarray` (the last axe as N // 2 + 1 length).

<a name="udft.irdftn"></a>
# irdftn

```python
irdftn(inarray: array, shape: Tuple[int]) -> array
```

ND real unitary inverse discrete Fourier transform

Consider the Hermitian property of input and return real values.

### Parameters
inarray : array-like
    The array to transform of complex values.

shape : tuple of int
    The output shape of the `len(shape)` last axes.

### Returns
outarray : array-like
    The real DFT of `inarray`.

<a name="udft.dft2"></a>
# dft2

```python
dft2(inarray: array) -> array
```

2D unitary discrete Fourier transform

Compute the unitary discrete Fourier transform on the last 2 axes.

### Parameters

inarray : array-like
    The array to transform.

### Returns

outarray : array-like
    The DFT of `inarray` with same shape.

<a name="udft.idft2"></a>
# idft2

```python
idft2(inarray: array) -> array
```

2D unitary inverse discrete Fourier transform

Compute the unitary IDFT on the last 2 axes.

### Parameters

inarray : array-like
    The array to transform.

### Returns

outarray : array-like
    The IDFT of `inarray` with same shape.

<a name="udft.rdft"></a>
# rdft

```python
rdft(inarray: array) -> array
```

1D real unitary discrete Fourier transform

Compute the unitary real DFT on the last axis. Consider the Hermitian
property when the input is real.

### Parameters

inarray : array-like
    The array to transform.

### Returns

outarray : array-like
    The real DFT of `inarray`, where the last dim as length N//2+1.

<a name="udft.rdft2"></a>
# rdft2

```python
rdft2(inarray: array) -> array
```

2D real unitary discrete Fourier transform

Compute the unitary real DFT on the last 2 axes. Consider the Hermitian
property when the input is real.

### Parameters

inarray : array-like
    The array to transform.

### Returns

outarray : array-like
    The real DFT of `inarray`, where the last dim as length N//2+1.

<a name="udft.norm"></a>
# norm

```python
norm(inarray: array, real: bool = True) -> float
```

Return l2-norm of array in discrete Fourier space

### Parameters

inarray : array-like
    The input array.

real : boolean, optional
    If True, `array` is supposed to contain half of the frequency plane.

### Returns

norm : float

<a name="udft.crandn"></a>
# crandn

```python
crandn(shape: Tuple[int]) -> array
```

Draw from white complex Normal

Draw unitary DFT of real white Gaussian field of zero mean and variance
unity. Does not consider hermitian property, `shape` is supposed to consider
half of the frequency plane already.

<a name="udft.ir2fr"></a>
# ir2fr

```python
ir2fr(imp_resp: array, shape: Tuple[int], origin: Tuple[int] = None, real: bool = True) -> array
```

Compute the frequency response from impulse responses

This function makes the necessary correct zero-padding, zero convention,
correct DFT etc.

The Fourier transform is performed on the last `len(shape)` dimensions for
efficiency (C-order array).

### Parameters

imp_resp : array-like
    The impulse responses.

shape : tuple of int
    A tuple of integer corresponding to the target shape of the frequency
    responses, without hermitian property. The DFT is performed on the
    `len(shape)` last axis of ndarray.

origin : tuple of int, optional
    The index of the origin (0, 0) of the impulse response. The center by
    default (shape[i] // 2).

real : boolean, optional
    If True, `imp_resp` is supposed real, and read DFT is used.

### Returns

y : array-like
  The frequency responses of shape `shape` on the last `len(shape)`
  dimensions.

### Notes

- The output is returned as C-contiguous array.
- For convolution, the result has to be used with unitary discrete Fourier
  transform for the signal (udftn or equivalent).

<a name="udft.fr2ir"></a>
# fr2ir

```python
fr2ir(freq_resp: array, shape: Tuple[int], origin: Tuple[int] = None, real: bool = True) -> array
```

Return the impulse responses from frequency responses

This function makes the necessary correct zero-padding, zero convention,
correct DFT etc. to compute the impulse responses from frequency responses.

The IR array is supposed to have the origin in the middle of the array.

The Fourier transform is performed on the last `len(shape)` dimensions for
efficiency (C-order array).

### Parameters

freq_resp : array-like
   The frequency responses.

shape : tuple of int
   Output shape of the impulse responses.

origin : tuple of int, optional
    The index of the origin (0, 0) of output the impulse response. The center by
    default (shape[i] // 2).

real : boolean, optional
   If True, imp_resp is supposed real, and real DFT is used.

### Returns

y : array-like
   The impulse responses of shape `shape` on the last `len(shape)` axes.

### Notes

- The output is returned as C-contiguous array.
- For convolution, the result has to be used with unitary discrete Fourier
  transform for the signal (udftn or equivalent).

<a name="udft.diff_op"></a>
# diff\_op

```python
diff_op(ndim, axe)
```

Return the impulse response of first order differences

### Parameters

ndim : int
    The number of dimensions.

axe : int
    The axe where the diff operates.

### Returns

out : array_like
    The impulse response

<a name="udft.Laplacian"></a>
# Laplacian

```python
Laplacian(ndim: int) -> array
```

Return the Laplacian impulse response

The second-order difference in each axis.

### Parameters

ndim : int
    The dimension of the Laplacian.

### Returns

out : array_like
    The impulse response
