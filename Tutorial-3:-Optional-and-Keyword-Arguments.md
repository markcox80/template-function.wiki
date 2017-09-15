Template functions support optional and keyword arguments. The values
of these arguments also impact the specialization selection process.

This design choice leads to a major difference between template
functions and generic functions. Closures that evaluate the
initialization forms of optional or keyword arguments are part of the
state of the template function.

The example below creates a template function which destructively
subtracts the mean from an array. A user can avoid the mean
calculation by using the keyword parameter *mean*.

```lisp
(eval-when (:compile-toplevel :load-toplevel :execute)
  (defun make-lambda-form (argspec)
     (destructuring-argument-specification (<array> &key ((:mean <mean>) 'number)) argspec
       `(lambda (array &key mean)
          (declare (type ,<array> array)
                   (type ,<mean> mean))
          (let* ((mean (coerce mean (array-element-type array))))
            (dotimes (i (array-total-size array))
              (setf (row-major-aref array i) (- (row-major-aref array i)
                                                mean))))
          (values)))))

(eval-when (:compile-toplevel :load-toplevel :execute)
  (defun make-function-type (argspec)
    `(function ,argspec (values))))

(defun compute-mean (array)
  (let* ((count (array-total-size array)))
    (when (zerop count)
      (error "Invalid array."))
    (/ (loop
          for i from 0 below (array-total-size array)
          sum (row-major-aref array i))
        count)))

(define-template nremove-mean (array &key (mean (the number (compute-mean array))))
  (:lambda-form-function #'make-lambda-form)
  (:function-type-function #'make-function-type))

(require-instantiations (nremove-mean (array)
                                      ((simple-array double-float))))
```
