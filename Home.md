#作業メモ

・CGi参考：https://www.jiriki.co.jp/blog/python/python-postmethod-form
・output修正案
#sigmoidなくす
#self.output = tf.matmul(self.z, self.w_2) + self.b_2
#self.output_norm = self.output / tf.sqrt(tf.reduce_sum(tf.matmul(self.output, self.output)))

