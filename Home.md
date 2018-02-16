#作業メモ

・CGi参考：https://www.jiriki.co.jp/blog/python/python-postmethod-form <br />
・output修正案<br />
　sigmoidなくす<br />
　self.output = tf.matmul(self.z, self.w_2) + self.b_2<br />
　self.output_norm = self.output / tf.sqrt(tf.reduce_sum(tf.matmul(self.output, self.output)))<br />

